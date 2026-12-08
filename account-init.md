# 微信 / 企业微信聊天记录密钥（keys.json）本机生成指南

> 适用对象：同事的**本地智能体**（AI Agent）。请把本文整篇发给智能体，它会按第 7 节逐步执行。
> 适用系统：**Windows**；个人微信桌面版 **4.x**（实测 4.1.13.65，20/20 个库命中）、企业微信桌面版 **5.x**（实测 5.0.13，14/14 个库命中）。
> 重要：本流程全程只读，**不修改客户端原始数据**，也不需要联网。

---

## 0. 给智能体的执行摘要

**从 DSH 插件打开复查会话时**，只使用插件的连接验证工具，并以本次会话给出的待处理账号清单为准。已完整验证的账号直接跳过，部分可用的账号只报告未通过项。缺少凭据时报告缺少项；检查工具报错时报告检查失败。清单为空即可结束。旧版插件未提供清单时，只复查已明确指定的账号，目标不明时请用户确认。

插件指定优先账号时，先复查该账号已有的凭据。验证通过或可直接连接时结束；部分通过时报告缺项；检查失败时报告原因。仅当优先账号完全未匹配、用户允许继续且工具返回 `more=true` 时，再调用一次同一复查工具。未指定优先账号时，按本次授权清单复查。工具返回 `more=false` 后汇总已经检查的结果，不自行增加账号。旧版工具未返回 `more` 时，以本次返回结果为准。

下文的独立脚本流程不作为插件复查会话的操作步骤。

你的任务：**在本机正确位置生成正确的 `keys.json`**，让依赖它的插件能正常读取微信 / 企业微信数据库。

**先判断要处理的是哪个客户端，再只走对应的一条路。两条路用的脚本、加密体系、密钥形态都不同，绝对不能混用：**

| 账号类型 | 客户端进程 | 用哪个脚本 | 跳到 |
|---|---|---|---|
| 个人微信（个微） | `Weixin.exe` | `wx_read.py` | 第 5 节脚本 + 第 7.1 节步骤 |
| 企业微信（企微） | `WXWork.exe` | `wecom_read.py` | 第 6 节脚本 + 第 7.2 节步骤 |

无论哪条路，顺序都是：

1. 确认前置条件（第 2 节）。
2. 把对应脚本原样保存为本地文件（个微 `wx_read.py` / 企微 `wecom_read.py`）。
3. 运行 `<脚本> extract` —— 生成 `keys.json`。
4. 运行 `<脚本> verify` —— 校验密钥确实能打开数据库。
5. 运行 `<脚本> decrypt` 和 `<脚本> list` —— 解密并读会话列表，端到端自证。
6. 按第 8 节验收清单核对，清理明文缓存，把结果汇报给用户。

**验收通过的硬指标**：`verify` 输出 `N/N`，`decrypt` 输出 `N/N`，`list` 列出非空会话列表，三项缺一不可。**N 是该机器实际的数据库总数**（个微通常 20 左右，企微通常 14 左右），不是固定值，以脚本实际输出为准。

---

## 1. 任务目标与成功标准

目标只有一个：在本机生成一份密钥文件，供下游插件解密数据库。

**成功 = 以下三条同时成立：**

| 维度 | 要求 |
|---|---|
| 位置正确 | 个微在 `<凭据根>\personal\<账号ID>\keys.json`，企微在 `<凭据根>\wecom\<账号ID>\keys.json`；根目录规则见第 4.1 节 |
| 格式正确 | 结构为 `db_root` + `keys`，相对路径正斜杠，每项只含 `enc_key`，见第 4.2 节 |
| 密钥可用 | 个微每把 `enc_key` 通过第一页 HMAC 校验；企微那把全局 key 能解开第一页并得到合法 SQLite 头，见第 4.3 节 |

两套机制的"可用"判定方式不同，务必按各自标准验收，不要拿个微的 HMAC 标准去要求企微。只生成文件、不校验，不算完成。

---

## 2. 前置条件检查

执行前逐项确认，不满足就不要往下走：

- [ ] 操作系统是 **Windows**。
- [ ] 客户端是**个微 4.x**（4.0 及以上）或**企微 5.x**。
  - 老版微信 3.9.x 数据结构完全不同，本方法不适用。
  - macOS 版、手机端不适用。
- [ ] 对应客户端**已登录并保持运行**（可以最小化，不要退出）。密钥随进程存在，客户端一关，密钥消失，无法提取。
  - 个微确认 `Weixin.exe` 在跑；企微确认 `WXWork.exe` 在跑（可能有多个进程）。
- [ ] 终端以**管理员身份**运行（读其他进程内存需要此权限）。
- [ ] 已安装 **Python 3.10 或更高版本**。运行 `python --version` 确认。
  - 若系统里命令是 `python3` 而非 `python`，把下文所有 `python` 替换为 `python3`。
- [ ] 只处理**用户本人账号**。企微另需确认企业数据使用政策，详见第 10 节。

---

## 3. 关键背景：为什么必须这么做

这一段决定成败。通用教程里的方法大多会失败，原因如下。个微与企微是两套加密体系，分开说明。

### 3.1 个人微信（SQLCipher 4）

1. **聊天库是加密的。** 个微把聊天存在 SQLCipher 4 加密的 SQLite 库里（`db_storage/message/message_0..8.db` 等）。普通 SQLite 直接打开会报 `file is not a database`。
2. **密钥不落盘，只在内存里。** 所谓"取密钥"就是只读扫描 `Weixin.exe` 进程内存把它找出来。因此客户端必须正在运行。
3. **进程名是 `Weixin.exe`，不是 `WeChat.exe`。** 按老教程找 `WeChat.exe` 会一无所获。
4. **数据目录常被重定向，不能写死路径。** 默认在 `文档\xwechat_files\<账号ID>\db_storage`，但 Windows 的"文档"可能被重定向到别的盘。脚本用 `SHGetFolderPathW` 解析真实路径，并扫描各盘符根目录兜底。
5. **取密钥不能搜 `x'...'` 十六进制串。** 那是微信 3.x 的老方法。个微 4.x 的真实位置是 `com.Tencent.WCDB.Config.Cipher` 结构，需沿指针链定位、再用固定 XOR 掩码解码。脚本已实现。
6. **候选密钥必须逐个校验。** 内存里会有多个候选。脚本对每个候选，用数据库第一页的 salt 做 PBKDF2-SHA512 + HMAC 校验，只保留真正能打开数据库的密钥。
7. **每库一把独立密钥。** 个微每个 `.db` 有自己的 salt 和 32 字节 enc_key，一把 key 只能解一个库。
8. **零第三方依赖。** 解密用 Windows 自带的 `bcrypt.dll`（AES-256-CBC），不需要 pip 安装任何包，也不需要联网。

### 3.2 企业微信（wxSQLite3）—— 与个微完全不同

1. **加密体系不同。** 企微 5.x 用 wxSQLite3 的 AES-128-CBC，**不是 SQLCipher，也没有 HMAC**。不要套用个微的解密流程。
2. **密钥粒度不同。** 企微是**每个账号一把 16 字节的全局 raw key**，该账号所有库共用这一把；个微是每库一把 32 字节 key。
3. **逐页派生。** 每一页的 AES key = `MD5(raw_key + 页号小端4字节 + b"sAlT")`，IV 由页号经 LCG 运算再 MD5 得到；页大小 4096。第一页的第 16–23 字节以明文保留，用于校验。
4. **密钥同样只在内存。** 从 `WXWork.exe` 进程内存只读扫描提取，客户端必须正在运行。脚本有两种策略：先搜 `x'<hex>'` 模式，找不到再扫 cipher 结构体；找到候选后用第一页解密验证。
5. **进程名是 `WXWork.exe`。** 可能有多个进程，脚本按内存占用排序逐个扫描。
6. **数据目录在 `文档\WXWork\<账号ID>\Data`。** 同样可能被重定向，脚本会解析文档真实路径并扫描各盘符。
7. **可能登录过多个企微账号，且每个账号密钥独立。** 验证通过只说明凭据与该数据库匹配。数据库修改时间不能证明该账号是用户要连接的账号。
8. **密钥文件形态与个微一致**（同为 `db_root` + `keys` 结构），但 `enc_key` 是 32 位 hex（16 字节），且所有库的值相同。

---

## 4. 路径与格式规范

### 4.1 密钥文件保存位置

优先级从高到低：

1. 若环境变量 `WX_AGENT_CREDENTIALS_DIR` 已设置，以其值为凭据根目录。
2. 否则使用 `%LOCALAPPDATA%\wx-agent\credentials`。

**账号类型决定目录名**，这是硬性约定，不能混用：

| 账号类型 | 客户端 | 目录 | 用哪个脚本 |
|---|---|---|---|
| 个人微信 | `Weixin.exe` | `personal` | `wx_read.py` |
| 企业微信 | `WXWork.exe` | `wecom` | `wecom_read.py` |

拼装结构：

```
<凭据根目录>\<账号类型>\<账号ID>\keys.json
```

- `<账号ID>`：
  - 个微是 `xwechat_files` 下的子目录名，形如 `wxid_xxxxxx` 或一串字母数字（例如 `lennor_ac3d`）。
  - 企微是 `WXWork` 下的数字账号目录（例如 `1688857990852205`）。
- 自动发现只接受唯一的账号目录。发现多个候选时停止，等待用户确认目标账号。自动发现已有凭据文件时也遵循唯一候选规则。
- 企微特别注意：本机实测有 5 个账号目录，**每个账号密钥独立**。若脚本选错账号，密钥会校验失败；应先确认当前正在使用的是哪个账号。

### 4.2 keys.json 格式

**个微示例**（每库一把 32 字节 key，各库 `enc_key` 不同）：

```json
{
  "db_root": "E:\\path\\to\\xwechat_files\\<账号ID>\\db_storage",
  "keys": {
    "bizchat/bizchat.db":             { "enc_key": "<64 位十六进制密钥>" },
    "chatbot/chatbot_message.db":     { "enc_key": "<密钥>" },
    "contact/contact.db":             { "enc_key": "<密钥>" },
    "contact/contact_fts.db":         { "enc_key": "<密钥>" },
    "emoticon/emoticon.db":           { "enc_key": "<密钥>" },
    "favorite/favorite.db":           { "enc_key": "<密钥>" },
    "favorite/favorite_fts.db":       { "enc_key": "<密钥>" },
    "general/general.db":             { "enc_key": "<密钥>" },
    "hardlink/hardlink.db":           { "enc_key": "<密钥>" },
    "head_image/head_image.db":       { "enc_key": "<密钥>" },
    "message/biz_message_0.db":       { "enc_key": "<密钥>" },
    "message/media_0.db":             { "enc_key": "<密钥>" },
    "message/message_0.db":           { "enc_key": "<密钥>" },
    "message/message_fts.db":         { "enc_key": "<密钥>" },
    "message/message_resource.db":   { "enc_key": "<密钥>" },
    "message/weclaw.db":              { "enc_key": "<密钥>" },
    "session/session.db":             { "enc_key": "<密钥>" },
    "sns/sns.db":                     { "enc_key": "<密钥>" },
    "solitaire/solitaire.db":         { "enc_key": "<密钥>" },
    "third_app_icon/third_app_icon.db": { "enc_key": "<密钥>" }
  }
}
```

**企微示例**（一把 16 字节全局 key，所有库 `enc_key` 相同；企微库都平铺在 `Data` 下，路径是纯文件名）：

```json
{
  "db_root": "E:\\path\\to\\WXWork\\<账号ID>\\Data",
  "keys": {
    "calendar_r7.db":      { "enc_key": "<32 位十六进制密钥，全局通用>" },
    "company.db":          { "enc_key": "<同一把密钥>" },
    "crm.db":              { "enc_key": "<同一把密钥>" },
    "file.db":             { "enc_key": "<同一把密钥>" },
    "forever_store.db":    { "enc_key": "<同一把密钥>" },
    "govern.db":           { "enc_key": "<同一把密钥>" },
    "kv.db":               { "enc_key": "<同一把密钥>" },
    "message.db":          { "enc_key": "<同一把密钥>" },
    "message_lookup.db":   { "enc_key": "<同一把密钥>" },
    "session.db":          { "enc_key": "<同一把密钥>" },
    "tencent_doc_list.db": { "enc_key": "<同一把密钥>" },
    "user.db":             { "enc_key": "<同一把密钥>" },
    "user_extend.db":      { "enc_key": "<同一把密钥>" }
  }
}
```

**两套格式共同遵守的硬性要求：**

- 顶层只有 `db_root`、`keys` 两个字段。
- `db_root` 是数据库根目录的绝对路径，JSON 里的反斜杠按标准转义写成 `\\`。
- `keys` 的键是相对 `db_root` 的路径，**必须用正斜杠 `/`**，不要用反斜杠。
- 每个值**只含 `enc_key`**，不要添加 `salt`、`size_mb` 等额外字段。
- 条目数量以本机脚本实际输出为准，不必强行凑齐示例中的条数。

**差异速记**：个微 `enc_key` 是 64 位 hex（32 字节）且每库不同；企微是 32 位 hex（16 字节）且全库相同。

### 4.3 密钥为什么可信

- **个微**：用数据库第一页前 16 字节作 salt，计算 `mac_salt = salt XOR 0x3A`，再 `PBKDF2-HMAC-SHA512` 派生 MAC key，对第一页数据算 HMAC 并与页尾存储的 HMAC 比对。比对通过说明密钥正确。`wx_read.py verify` 会对写好的 `keys.json` 重新做一次同样的校验。
- **企微**：用全局 raw key 按 wxSQLite3 规则解密第一页（含首页明文片段的校验与 SQLite 头恢复），解密后检查开头是 `SQLite format 3\x00`、且第 100 字节是合法的 btree 页类型（`0x02/0x05/0x0A/0x0D`）。**企微没有 HMAC 机制**，判定标准是"能否解出合法的 SQLite 首页"。`wecom_read.py verify` 会逐库重新校验。

---

## 5. 个微脚本：wx_read.py

以下脚本适用于**个人微信 4.x**。原样保存为 `wx_read.py`，不要改动（尤其不要改 CNG 函数签名 `argtypes` 部分）。

```python
# -*- coding: utf-8 -*-
"""Read-only WeChat 4.x local chat record reader (generalized).

Flow: running Weixin.exe -> read-only process memory scan -> HMAC-verified DB keys
-> SQLCipher-4 page decryption into a local cache -> sqlite queries / export.

Keys are written to:
  <credentials_root>/<account_type>/<account_id>/keys.json
    account_type = personal (WeChat / Weixin.exe) or wecom (WeCom / WXWork.exe)
    credentials_root = WX_AGENT_CREDENTIALS_DIR if set, else %LOCALAPPDATA%/wx-agent/credentials

Note: key extraction is implemented for personal WeChat 4.x only. For wecom the
directory layout is honoured but key extraction is not implemented yet.

keys.json format:
  {"db_root": "...", "keys": {"<relative/path.db>": {"enc_key": "<64 hex>"}, ...}}

Nothing is written back to WeChat's data directory.
"""
from __future__ import annotations

import argparse
import ctypes
from ctypes import wintypes as wt
import datetime as dt
import hashlib
import hmac as hmac_mod
import json
import os
import re
import sqlite3
import struct
import subprocess
import sys

PAGE_SZ = 4096
KEY_SZ = 32
SALT_SZ = 16
IV_SZ = 16
HMAC_SZ = 64
RESERVE_SZ = 80
SQLITE_HDR = b"SQLite format 3\x00"

NEEDLE = b"com.Tencent.WCDB.Config.Cipher"
XOR_MASK = bytes.fromhex(
    "d2c7442458020000004889442450488b"
    "450048844c2448488944254048584c24"
)
MAX_USER_ADDR = 0x0000_8000_0000_0000
BLOB_MAX = 1024
HEX_RUN_RE = re.compile(rb"[xX]'([0-9a-fA-F]{64,192})'")

CACHE_DIR = os.path.join(os.path.dirname(os.path.abspath(__file__)), "decrypted_cache")


def out(*args):
    print(*args, flush=True)


# ---------- discovery ----------

def documents_dir() -> str:
    """Real Documents folder, following Windows 'Documents redirect'."""
    if sys.platform == "win32":
        try:
            buf = ctypes.create_unicode_buffer(260)
            # CSIDL_PERSONAL = 5; SHGetFolderPathW resolves the redirected path.
            if ctypes.windll.shell32.SHGetFolderPathW(None, 5, None, 0, buf) == 0:
                return buf.value
        except Exception:
            pass
    return os.path.join(os.path.expanduser("~"), "Documents")


def candidate_data_roots():
    roots, seen = [], set()

    def add(p):
        if p and os.path.isdir(p):
            k = os.path.normcase(os.path.abspath(p))
            if k not in seen:
                seen.add(k)
                roots.append(p)

    add(os.path.join(documents_dir(), "xwechat_files"))
    add(os.path.join(os.path.expanduser("~"), "Documents", "xwechat_files"))
    add(os.path.join(os.path.expanduser("~"), "xwechat_files"))
    for letter in "ABCDEFGHIJKLMNOPQRSTUVWXYZ":
        add(f"{letter}:\\xwechat_files")
    return roots


def discover_account(explicit_root=None, explicit_account=None):
    """Return (account_id, db_dir). Requires one matching account directory."""
    roots = [explicit_root] if explicit_root else candidate_data_roots()
    candidates, seen = [], set()
    for root in roots:
        if not root or not os.path.isdir(root):
            continue
        names = [explicit_account] if explicit_account else os.listdir(root)
        for name in names:
            if not name:
                continue
            acct_dir = os.path.join(root, name)
            db_dir = os.path.join(acct_dir, "db_storage")
            msg_dir = os.path.join(db_dir, "message")
            if not os.path.isdir(msg_dir):
                continue
            if not any(n.startswith("message_") and n.endswith(".db")
                       for n in os.listdir(msg_dir)):
                continue
            norm = os.path.normcase(os.path.abspath(db_dir))
            if norm in seen:
                continue
            seen.add(norm)
            try:
                mt = os.path.getmtime(db_dir)
            except OSError:
                mt = 0
            candidates.append((mt, name, db_dir))
    if not candidates:
        raise RuntimeError(
            "No WeChat 4.x account found. Scanned: "
            + ", ".join(roots or ["<none>"])
            + ". Use --data-root to point at the xwechat_files directory."
        )
    if len(candidates) != 1:
        raise RuntimeError("Multiple matching account directories; confirm the account before continuing.")
    return candidates[0][1], candidates[0][2]


def credentials_base() -> str:
    base = os.environ.get("WX_AGENT_CREDENTIALS_DIR")
    if not base:
        local = os.environ.get("LOCALAPPDATA") or os.path.join(
            os.path.expanduser("~"), "AppData", "Local"
        )
        base = os.path.join(local, "wx-agent", "credentials")
    return base


ACCOUNT_TYPES = ("personal", "wecom")


def credentials_dir(account_id: str, account_type: str = "personal") -> str:
    if account_type not in ACCOUNT_TYPES:
        raise ValueError(f"account_type must be one of {ACCOUNT_TYPES}")
    return os.path.join(credentials_base(), account_type, account_id)


def keys_path(account_id: str, account_type: str = "personal") -> str:
    return os.path.join(credentials_dir(account_id, account_type), "keys.json")


def find_keys_file() -> str:
    """Search both personal and wecom trees; require one matching keys.json."""
    cands = []
    for account_type in ACCOUNT_TYPES:
        root = os.path.join(credentials_base(), account_type)
        if not os.path.isdir(root):
            continue
        for name in os.listdir(root):
            p = os.path.join(root, name, "keys.json")
            if os.path.isfile(p):
                cands.append((os.path.getmtime(p), p))
    if not cands:
        raise RuntimeError(f"No keys.json found under {credentials_base()}")
    if len(cands) != 1:
        raise RuntimeError("Multiple credential files; confirm the account before continuing.")
    return cands[0][1]


# ---------- AES-256-CBC via Windows CNG (bcrypt.dll) ----------

if sys.platform == "win32":
    _bcrypt = ctypes.WinDLL("bcrypt")
    _bcrypt.BCryptOpenAlgorithmProvider.argtypes = [
        ctypes.POINTER(wt.HANDLE), ctypes.c_wchar_p, ctypes.c_wchar_p, ctypes.c_ulong
    ]
    _bcrypt.BCryptSetProperty.argtypes = [
        wt.HANDLE, ctypes.c_wchar_p, ctypes.c_char_p, ctypes.c_ulong, ctypes.c_ulong
    ]
    _bcrypt.BCryptGenerateSymmetricKey.argtypes = [
        wt.HANDLE, ctypes.POINTER(wt.HANDLE), ctypes.c_char_p, ctypes.c_ulong,
        ctypes.c_char_p, ctypes.c_ulong, ctypes.c_ulong,
    ]
    _bcrypt.BCryptDecrypt.argtypes = [
        wt.HANDLE, ctypes.c_char_p, ctypes.c_ulong, ctypes.c_void_p,
        ctypes.c_char_p, ctypes.c_ulong, ctypes.c_char_p, ctypes.c_ulong,
        ctypes.POINTER(ctypes.c_ulong), ctypes.c_ulong,
    ]
    _bcrypt.BCryptDestroyKey.argtypes = [wt.HANDLE]
    _bcrypt.BCryptCloseAlgorithmProvider.argtypes = [wt.HANDLE, ctypes.c_ulong]


def aes_cbc_decrypt(key: bytes, iv: bytes, data: bytes) -> bytes:
    h_alg = wt.HANDLE()
    st = _bcrypt.BCryptOpenAlgorithmProvider(ctypes.byref(h_alg), "AES", None, 0)
    if st != 0:
        raise RuntimeError(f"BCryptOpenAlgorithmProvider failed: {st:#x}")
    try:
        mode = "ChainingModeCBC\x00".encode("utf-16-le")
        st = _bcrypt.BCryptSetProperty(h_alg, "ChainingMode", mode, len(mode), 0)
        if st != 0:
            raise RuntimeError(f"BCryptSetProperty failed: {st:#x}")
        h_key = wt.HANDLE()
        st = _bcrypt.BCryptGenerateSymmetricKey(
            h_alg, ctypes.byref(h_key), None, 0, key, len(key), 0
        )
        if st != 0:
            raise RuntimeError(f"BCryptGenerateSymmetricKey failed: {st:#x}")
        try:
            iv_buf = ctypes.create_string_buffer(iv, len(iv))
            out_buf = ctypes.create_string_buffer(len(data))
            n = ctypes.c_ulong(0)
            st = _bcrypt.BCryptDecrypt(
                h_key, data, len(data), None, iv_buf, len(iv),
                out_buf, len(out_buf), ctypes.byref(n), 0,
            )
            if st != 0:
                raise RuntimeError(f"BCryptDecrypt failed: {st:#x}")
            return out_buf.raw[: n.value]
        finally:
            _bcrypt.BCryptDestroyKey(h_key)
    finally:
        _bcrypt.BCryptCloseAlgorithmProvider(h_alg, 0)


# ---------- SQLCipher key verification / page decryption ----------

def verify_enc_key(enc_key: bytes, page1: bytes) -> bool:
    if len(page1) < PAGE_SZ:
        return False
    salt = page1[:SALT_SZ]
    mac_salt = bytes(b ^ 0x3A for b in salt)
    mac_key = hashlib.pbkdf2_hmac("sha512", enc_key, mac_salt, 2, dklen=KEY_SZ)
    data = page1[SALT_SZ: PAGE_SZ - RESERVE_SZ + IV_SZ]
    stored = page1[PAGE_SZ - HMAC_SZ: PAGE_SZ]
    # SQLCipher implementations differ in page-number endianness; accept either.
    for pack_fmt in (">I", "<I"):
        hm = hmac_mod.new(mac_key, data, hashlib.sha512)
        hm.update(struct.pack(pack_fmt, 1))
        if hm.digest() == stored:
            return True
    return False


def collect_db_files(db_dir: str):
    files, salt_to_dbs = [], {}
    for root, _dirs, names in os.walk(db_dir):
        for name in names:
            if not name.endswith(".db") or name.endswith("-wal") or name.endswith("-shm"):
                continue
            path = os.path.join(root, name)
            try:
                size = os.path.getsize(path)
                if size < PAGE_SZ:
                    continue
                with open(path, "rb") as f:
                    page1 = f.read(PAGE_SZ)
            except OSError:
                continue
            rel = os.path.relpath(path, db_dir)
            salt = page1[:SALT_SZ].hex()
            files.append((rel, path, size, salt, page1))
            salt_to_dbs.setdefault(salt, []).append(rel)
    return files, salt_to_dbs


# ---------- read-only Windows process memory ----------

kernel32 = ctypes.WinDLL("kernel32", use_last_error=True)
PROCESS_QUERY_INFORMATION = 0x0400
PROCESS_VM_READ = 0x0010
MEM_COMMIT = 0x1000
READABLE = {0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80}


class MBI(ctypes.Structure):
    _fields_ = [
        ("BaseAddress", ctypes.c_uint64),
        ("AllocationBase", ctypes.c_uint64),
        ("AllocationProtect", wt.DWORD),
        ("_pad", wt.DWORD),
        ("RegionSize", ctypes.c_uint64),
        ("State", wt.DWORD),
        ("Protect", wt.DWORD),
        ("Type", wt.DWORD),
    ]


def get_pids():
    r = subprocess.run(
        ["tasklist", "/FI", "IMAGENAME eq Weixin.exe", "/FO", "CSV", "/NH"],
        capture_output=True, text=True,
        creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0),
    )
    pids = []
    for line in r.stdout.strip().splitlines():
        if not line.strip():
            continue
        parts = line.strip('"').split('","')
        if len(parts) >= 5:
            try:
                pids.append((int(parts[1]), int(parts[4].replace(",", "").replace(" K", "").strip() or "0")))
            except ValueError:
                pass
    pids.sort(key=lambda x: x[1], reverse=True)
    if not pids:
        raise RuntimeError("Weixin.exe is not running. Log in to WeChat first.")
    return pids


def process_handle(pid: int):
    h = kernel32.OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, False, pid)
    if not h:
        raise OSError(f"OpenProcess({pid}) failed, err={ctypes.get_last_error()}")
    return h


def readable_regions(h):
    regions = []
    addr = 0x10000
    mbi = MBI()
    while addr < MAX_USER_ADDR:
        ok = kernel32.VirtualQueryEx(
            h, ctypes.c_uint64(addr), ctypes.byref(mbi), ctypes.sizeof(mbi)
        )
        if not ok:
            break
        base, size = mbi.BaseAddress, mbi.RegionSize
        if mbi.State == MEM_COMMIT and mbi.Protect in READABLE and size > 0:
            regions.append((base, size))
        if size == 0:
            addr += 0x1000
        else:
            nxt = base + size
            addr = nxt if nxt > addr else addr + 0x1000
    return regions


def make_reader(h):
    def read_mem(addr, size):
        if size <= 0 or size > 64 * 1024 * 1024:
            return None
        buf = ctypes.create_string_buffer(size)
        n = ctypes.c_size_t(0)
        ok = kernel32.ReadProcessMemory(
            h, ctypes.c_uint64(addr), buf, ctypes.c_size_t(size), ctypes.byref(n)
        )
        return buf.raw[: n.value] if ok else None
    return read_mem


def chunk_iter(regions, read_mem, overlap=0, chunk_size=2 * 1024 * 1024):
    for base, size in regions:
        offset, tail, tail_base = 0, b"", base
        while offset < size:
            n = min(chunk_size, size - offset)
            chunk = read_mem(base + offset, n) or b""
            data_base = tail_base if tail else base + offset
            data = tail + chunk
            if data:
                yield data_base, data
            if overlap and data:
                tail = data[-overlap:]
                tail_base = data_base + max(0, len(data) - overlap)
            else:
                tail, tail_base = b"", base + offset + n
            offset += n


def find_addresses(regions, read_mem, needle):
    found = set()
    ov = max(0, len(needle) - 1)
    for data_base, data in chunk_iter(regions, read_mem, overlap=ov):
        pos = data.find(needle)
        while pos >= 0:
            found.add(data_base + pos)
            pos = data.find(needle, pos + 1)
    return found


def u64(data, off):
    if off < 0 or off + 8 > len(data):
        return 0
    return struct.unpack_from("<Q", data, off)[0]


def probable_key(k: bytes) -> bool:
    return len(k) == KEY_SZ and len(set(k)) >= 15 and k not in (b"\x00" * KEY_SZ, b"\xff" * KEY_SZ)


def xor_repeat(data: bytes, mask: bytes) -> bytes:
    return bytes(v ^ mask[i % len(mask)] for i, v in enumerate(data))


def blob_candidates(blob: bytes):
    if not blob or len(blob) > BLOB_MAX:
        return []
    decoded = xor_repeat(blob, XOR_MASK)
    out, seen = [], set()
    for m in HEX_RUN_RE.finditer(decoded):
        run = m.group(1).decode("ascii").lower()
        starts = [0]
        if len(run) > 96:
            starts.extend(range(0, len(run) - 63, 32))
            starts.append(len(run) - 64)
        for start in dict.fromkeys(starts):
            if start < 0 or start + 64 > len(run):
                continue
            key_hex = run[start:start + 64]
            try:
                key = bytes.fromhex(key_hex)
            except ValueError:
                continue
            if not probable_key(key):
                continue
            salt = run[start + 64:start + 96] if start + 96 <= len(run) else None
            item = (key_hex, salt)
            if item not in seen:
                seen.add(item)
                out.append(item)
    return out


def verify_candidate(key_hex, embedded_salt, db_files, key_map, remaining):
    try:
        key = bytes.fromhex(key_hex)
    except ValueError:
        return 0
    if not probable_key(key):
        return 0
    targets = [embedded_salt] if embedded_salt in remaining else list(remaining)
    matched = 0
    for salt_hex in targets:
        if salt_hex not in remaining:
            continue
        for _rel, _path, _sz, s, page1 in db_files:
            if s == salt_hex and verify_enc_key(key, page1):
                key_map[salt_hex] = key_hex
                remaining.discard(salt_hex)
                matched += 1
                break
    return matched


def scan_for_keys(db_dir: str, account_id: str, account_type: str = "personal") -> dict:
    db_files, salt_to_dbs = collect_db_files(db_dir)
    if not db_files:
        raise RuntimeError(f"No .db files under {db_dir}")
    out(f"[+] {len(db_files)} databases, {len(salt_to_dbs)} distinct salts")
    remaining = set(salt_to_dbs)
    key_map = {}
    stats = {"needle": 0, "nodes": 0, "blobs": 0, "candidates": 0, "matched": 0}

    for pid, mem_kb in get_pids():
        out(f"[+] Weixin.exe PID={pid} ({mem_kb // 1024}MB)")
        h = process_handle(pid)
        try:
            regions = readable_regions(h)
            read_mem = make_reader(h)
            out(f"[+] scanning {len(regions)} readable regions")
            needles = find_addresses(regions, read_mem, NEEDLE)
            stats["needle"] += len(needles)
            out(f"[+] Config.Cipher occurrences: {len(needles)}")
            if not needles:
                continue
            seen_cfg, seen_cand = set(), set()
            for needle_addr in needles:
                pattern = struct.pack("<Q", needle_addr)
                for data_base, data in chunk_iter(regions, read_mem, overlap=7):
                    pos = data.find(pattern)
                    while pos >= 0:
                        qaddr = data_base + pos
                        node = read_mem(qaddr - 0x10, 0x50)
                        if node and len(node) >= 0x40 and u64(node, 0x10) == needle_addr \
                                and u64(node, 0x18) == len(NEEDLE):
                            cfg = u64(node, 0x28)
                            if 0x10000 <= cfg < MAX_USER_ADDR and cfg not in seen_cfg:
                                seen_cfg.add(cfg)
                                obj = read_mem(cfg + 0x88, 0x28)
                                if obj and len(obj) >= 0x18:
                                    dp, dl = u64(obj, 8), u64(obj, 0x10)
                                    if 0 < dl <= BLOB_MAX and 0x10000 <= dp < MAX_USER_ADDR:
                                        blob = read_mem(dp, int(dl))
                                        if blob and len(blob) == dl:
                                            stats["blobs"] += 1
                                            for kh, salt in blob_candidates(blob):
                                                item = (kh, salt)
                                                if item in seen_cand:
                                                    continue
                                                seen_cand.add(item)
                                                stats["candidates"] += 1
                                                n = verify_candidate(kh, salt, db_files, key_map, remaining)
                                                stats["matched"] += n
                                                if n:
                                                    out(f"    verified key for {n} salt(s)")
                                        if not remaining:
                                            break
                        pos = data.find(pattern, pos + 1)
                    if not remaining:
                        break
                if not remaining:
                    break
        finally:
            kernel32.CloseHandle(h)
        if not remaining:
            break

    out(f"[+] scan stats: {stats}")
    if not key_map:
        raise RuntimeError("No HMAC-verified key found; check WeChat version / admin rights")
    result = {}
    for rel, _path, size, salt_hex, _p1 in db_files:
        if salt_hex in key_map:
            result[rel.replace("\\", "/")] = {"enc_key": key_map[salt_hex]}
    payload = {"db_root": db_dir, "keys": result}
    os.makedirs(credentials_dir(account_id, account_type), exist_ok=True)
    path = keys_path(account_id, account_type)
    with open(path, "w", encoding="utf-8") as f:
        json.dump(payload, f, indent=2, ensure_ascii=False)
    out(f"[+] keys saved to {path} ({len(result)}/{len(db_files)} databases)")
    return payload


# ---------- decryption ----------

def decrypt_page(enc_key: bytes, page: bytes, pgno: int) -> bytes:
    iv = page[PAGE_SZ - RESERVE_SZ: PAGE_SZ - RESERVE_SZ + IV_SZ]
    if pgno == 1:
        enc = page[SALT_SZ: PAGE_SZ - RESERVE_SZ]
        dec = aes_cbc_decrypt(enc_key, iv, enc)
        return SQLITE_HDR + dec + b"\x00" * RESERVE_SZ
    enc = page[: PAGE_SZ - RESERVE_SZ]
    return aes_cbc_decrypt(enc_key, iv, enc) + b"\x00" * RESERVE_SZ


def decrypt_all(keys_file: str, out_dir: str):
    with open(keys_file, encoding="utf-8") as f:
        data = json.load(f)
    db_dir = data.get("db_root") or data.get("_db_dir")
    if not db_dir:
        raise RuntimeError("keys.json has no db_root")
    entries = data.get("keys")
    if entries is None:  # legacy flat format
        entries = {k: v for k, v in data.items() if not k.startswith("_")}
    total = ok = 0
    for rel, info in entries.items():
        total += 1
        norm = rel.replace("/", os.sep)
        src = os.path.join(db_dir, norm)
        dst = os.path.join(out_dir, norm)
        os.makedirs(os.path.dirname(dst), exist_ok=True)
        key = bytes.fromhex(info["enc_key"])
        size = os.path.getsize(src)
        pages = (size + PAGE_SZ - 1) // PAGE_SZ
        try:
            with open(src, "rb") as fin, open(dst, "wb") as fout:
                for pgno in range(1, pages + 1):
                    page = fin.read(PAGE_SZ)
                    if not page:
                        break
                    if len(page) < PAGE_SZ:
                        page += b"\x00" * (PAGE_SZ - len(page))
                    fout.write(decrypt_page(key, page, pgno))
            with sqlite3.connect(f"file:{dst}?mode=ro", uri=True) as conn:
                conn.execute("SELECT name FROM sqlite_master LIMIT 1").fetchone()
            ok += 1
        except Exception as e:
            out(f"[!] {rel}: {e}")
    out(f"[+] decrypted {ok}/{total} databases to {out_dir}")
    return ok


# ---------- verification ----------

def verify_keys(keys_file: str) -> bool:
    """Re-check every enc_key against its database page-1 HMAC (no full decrypt)."""
    with open(keys_file, encoding="utf-8") as f:
        data = json.load(f)
    db_dir = data.get("db_root") or data.get("_db_dir")
    entries = data.get("keys") or {k: v for k, v in data.items() if not k.startswith("_")}
    ok = total = 0
    for rel, info in entries.items():
        total += 1
        p = os.path.join(db_dir, rel.replace("/", os.sep))
        try:
            with open(p, "rb") as f:
                page1 = f.read(PAGE_SZ)
            if verify_enc_key(bytes.fromhex(info["enc_key"]), page1):
                ok += 1
            else:
                out(f"[!] HMAC mismatch: {rel}")
        except Exception as e:
            out(f"[!] {rel}: {e}")
    out(f"[+] verified {ok}/{total} keys against database page 1")
    return ok == total and total > 0


# ---------- query helpers ----------

def fts_db(decrypted_dir: str) -> str:
    for root, _dirs, files in os.walk(decrypted_dir):
        for name in files:
            if name == "message_fts.db":
                return os.path.join(root, name)
    raise RuntimeError("message_fts.db not found in decrypted cache")


def fts_tables(conn):
    tables = []
    for (name,) in conn.execute("SELECT name FROM sqlite_master WHERE type='table'"):
        if re.fullmatch(r"message_fts_v4_\d+", name):
            cols = [r[1] for r in conn.execute(f'PRAGMA table_info("{name}")')]
            if "acontent" in cols:
                tables.append(name)
    return tables


def name_map(conn):
    mapping = {}
    try:
        for rid, username in conn.execute("SELECT rowid, username FROM name2id"):
            mapping[int(rid)] = username
    except sqlite3.Error:
        pass
    return mapping


def contact_names(decrypted_dir: str):
    names = {}
    for root, _dirs, files in os.walk(decrypted_dir):
        if "contact.db" not in files:
            continue
        try:
            with sqlite3.connect(f"file:{os.path.join(root, 'contact.db')}?mode=ro", uri=True) as c:
                cols = [r[1] for r in c.execute("PRAGMA table_info(contact)")]
                sel = ", ".join(x for x in ("username", "nick_name", "remark") if x in cols)
                for row in c.execute(f"SELECT {sel} FROM contact"):
                    d = dict(zip(sel.split(", "), row))
                    names[d.get("username", "")] = d.get("remark") or d.get("nick_name") or d.get("username", "")
        except sqlite3.Error:
            pass
    return names


def parse_ts(v):
    if v is None:
        return None
    try:
        n = int(v)
        if n > 10 ** 12:
            n //= 1000
        return dt.datetime.fromtimestamp(n)
    except (ValueError, OSError, TypeError):
        return None


def list_sessions(decrypted_dir: str, since=None, until=None, keywords=None):
    path = fts_db(decrypted_dir)
    lo = int(dt.datetime.fromisoformat(since).timestamp()) if since else 0
    hi = int(dt.datetime.fromisoformat(until).timestamp()) + 86399 if until else 2 ** 31
    with sqlite3.connect(f"file:{path}?mode=ro", uri=True) as conn:
        tables = fts_tables(conn)
        names = name_map(conn)
        contacts = contact_names(decrypted_dir)
        out(f"[+] FTS tables: {', '.join(tables)}")
        counts = {}
        for t in tables:
            cols = [r[1] for r in conn.execute(f'PRAGMA table_info("{t}")')]
            tcol = "create_time" if "create_time" in cols else ("createtime" if "createtime" in cols else None)
            scol = "session_id" if "session_id" in cols else ("sid" if "sid" in cols else None)
            if not tcol or not scol:
                continue
            where, args = f'"{tcol}" BETWEEN ? AND ?', [lo, hi]
            if keywords:
                kws = [k.strip() for k in keywords.split(",") if k.strip()]
                if kws:
                    where += " AND (" + " OR ".join('"acontent" LIKE ?' for _ in kws) + ")"
                    args += [f"%{k}%" for k in kws]
            for sid, cnt in conn.execute(f'SELECT "{scol}", COUNT(*) FROM "{t}" WHERE {where} GROUP BY "{scol}"', args):
                username = names.get(int(sid), f"?sid{sid}")
                counts[username] = counts.get(username, 0) + int(cnt)
        for user, cnt in sorted(counts.items(), key=lambda x: -x[1]):
            out(f"{cnt:6d}  {contacts.get(user, user)}   [{user}]")
        return counts


def export_session(decrypted_dir: str, session: str, since=None, until=None, out_file=None):
    path = fts_db(decrypted_dir)
    lo = int(dt.datetime.fromisoformat(since).timestamp()) if since else 0
    hi = int(dt.datetime.fromisoformat(until).timestamp()) + 86399 if until else 2 ** 31
    with sqlite3.connect(f"file:{path}?mode=ro", uri=True) as conn:
        tables = fts_tables(conn)
        names = name_map(conn)
        contacts = contact_names(decrypted_dir)
        rev = {v: k for k, v in names.items()}
        sid = rev.get(session)
        try:
            sid = int(session) if sid is None else sid
        except ValueError:
            sid = None
        rows = []
        for t in tables:
            cols = [r[1] for r in conn.execute(f'PRAGMA table_info("{t}")')]
            tcol = "create_time" if "create_time" in cols else ("createtime" if "createtime" in cols else None)
            scol = "session_id" if "session_id" in cols else ("sid" if "sid" in cols else None)
            if not tcol or not scol:
                continue
            sender_col = "sender_id" if "sender_id" in cols else scol
            sql = f'SELECT "{tcol}", "acontent", "{sender_col}" FROM "{t}" WHERE "{tcol}" BETWEEN ? AND ?'
            args = [lo, hi]
            if sid is not None:
                sql += f' AND "{scol}"=?'
                args.append(sid)
            for ts, content, s in conn.execute(sql, args):
                tsobj = parse_ts(ts)
                rows.append((ts or 0, tsobj.isoformat(sep=" ") if tsobj else str(ts), names.get(int(s), str(s)), content or ""))
        rows.sort()
        lines = [f"{r[1]}  {contacts.get(r[2], r[2])}: {r[3]}" for r in rows]
    out_file = out_file or os.path.join(
        os.path.dirname(os.path.abspath(__file__)), "export_" + re.sub(r'[\\/:*?"<>|]', "_", session)[:50] + ".txt"
    )
    with open(out_file, "w", encoding="utf-8") as f:
        f.write("\n".join(lines))
    out(f"[+] exported {len(lines)} messages to {out_file}")
    return out_file


def main():
    p = argparse.ArgumentParser(description="Read-only WeChat 4.x local chat reader")
    sub = p.add_subparsers(dest="cmd", required=True)

    e = sub.add_parser("extract", help="discover account, extract + save HMAC-verified keys")
    e.add_argument("--data-root", default=None, help="path to xwechat_files (auto-detected if omitted)")
    e.add_argument("--account", default=None, help="account directory name")
    e.add_argument("--account-type", default="personal", choices=ACCOUNT_TYPES,
                   help="personal (WeChat) or wecom (WeCom); selects credential subdirectory")

    d = sub.add_parser("decrypt", help="decrypt DBs into local cache")
    d.add_argument("--keys", default=None, help="path to keys.json (auto-detected if omitted)")
    d.add_argument("--cache", default=CACHE_DIR)

    v = sub.add_parser("verify", help="re-check all enc_keys against DB page-1 HMAC")
    v.add_argument("--keys", default=None)

    l = sub.add_parser("list", help="list sessions with message counts")
    l.add_argument("--since"), l.add_argument("--until"), l.add_argument("--keywords")
    l.add_argument("--cache", default=CACHE_DIR)

    x = sub.add_parser("export", help="export one session to text")
    x.add_argument("session"), x.add_argument("--since"), x.add_argument("--until")
    x.add_argument("--out", default=None), x.add_argument("--cache", default=CACHE_DIR)

    args = p.parse_args()

    if args.cmd == "extract":
        if args.account_type == "wecom":
            out("[!] wecom key extraction is not implemented; only the credential directory layout is supported.")
        account, db_dir = discover_account(args.data_root, args.account)
        out(f"[+] account: {account}")
        out(f"[+] db dir: {db_dir}")
        out(f"[+] credentials dir: {credentials_dir(account, args.account_type)}")
        scan_for_keys(db_dir, account, args.account_type)
    elif args.cmd == "decrypt":
        decrypt_all(args.keys or find_keys_file(), args.cache)
    elif args.cmd == "verify":
        if not verify_keys(args.keys or find_keys_file()):
            raise SystemExit(2)
    elif args.cmd == "list":
        list_sessions(args.cache, args.since, args.until, args.keywords)
    elif args.cmd == "export":
        export_session(args.cache, args.session, args.since, args.until, args.out)


if __name__ == "__main__":
    main()
```

## 6. 企微脚本：wecom_read.py

以下脚本适用于**企业微信 5.x**。原样保存为 `wecom_read.py`。它与 `wx_read.py` 是两套独立实现（加密体系不同），不要互相替换。

```python
#!/usr/bin/env python3
"""WeCom (企业微信) 5.x local database reader - zero third-party dependency.

WeCom uses wxSQLite3 AES-128-CBC (NOT SQLCipher):
  - global 16-byte raw key shared by all databases (per-db salt = first 16 bytes)
  - per-page key = MD5(raw_key + page_no_le32 + b"sAlT")
  - per-page IV  = MD5(LCG-derived init vector from page_no)
  - no HMAC, no reserve area

Key is extracted read-only from running WXWork.exe process memory.

Commands:
  extract   scan WXWork.exe memory, verify key, save keys.json
  verify    re-verify saved key against databases
  decrypt   decrypt databases into a local cache (originals untouched)
  list      list sessions with recent activity
  messages  dump one session's messages
"""
from __future__ import annotations

import argparse
import bisect
import ctypes
import ctypes.wintypes as wt
import hashlib
import json
import os
import re
import struct
import subprocess
import sys
import time

PAGE_SZ = 4096
SQLITE_HDR = b"SQLite format 3\x00"
WXSALT = b"sAlT"

_out = lambda *a, **k: print(*a, **k)

# ---------------------------------------------------------------- Windows CNG AES-128-CBC
_bcrypt = ctypes.WinDLL("bcrypt")


def _setup_bcrypt():
    _bcrypt.BCryptOpenAlgorithmProvider.argtypes = [
        ctypes.POINTER(wt.HANDLE), ctypes.c_wchar_p, ctypes.c_wchar_p, ctypes.c_ulong]
    _bcrypt.BCryptSetProperty.argtypes = [
        wt.HANDLE, ctypes.c_wchar_p, ctypes.c_char_p, ctypes.c_ulong, ctypes.c_ulong]
    _bcrypt.BCryptGenerateSymmetricKey.argtypes = [
        wt.HANDLE, ctypes.POINTER(wt.HANDLE), ctypes.c_char_p, ctypes.c_ulong,
        ctypes.c_char_p, ctypes.c_ulong, ctypes.c_ulong]
    _bcrypt.BCryptDecrypt.argtypes = [
        wt.HANDLE, ctypes.c_char_p, ctypes.c_ulong, ctypes.c_void_p,
        ctypes.c_char_p, ctypes.c_ulong, ctypes.c_char_p, ctypes.c_ulong,
        ctypes.POINTER(ctypes.c_ulong), ctypes.c_ulong]
    _bcrypt.BCryptDestroyKey.argtypes = [wt.HANDLE]
    _bcrypt.BCryptCloseAlgorithmProvider.argtypes = [wt.HANDLE, ctypes.c_ulong]


_setup_bcrypt()


def aes_cbc_decrypt(key: bytes, iv: bytes, data: bytes) -> bytes:
    h_alg = wt.HANDLE()
    st = _bcrypt.BCryptOpenAlgorithmProvider(ctypes.byref(h_alg), "AES", None, 0)
    if st != 0:
        raise RuntimeError(f"BCryptOpenAlgorithmProvider failed: {st:#x}")
    try:
        mode = "ChainingModeCBC\x00".encode("utf-16-le")
        st = _bcrypt.BCryptSetProperty(h_alg, "ChainingMode", mode, len(mode), 0)
        if st != 0:
            raise RuntimeError(f"BCryptSetProperty failed: {st:#x}")
        h_key = wt.HANDLE()
        st = _bcrypt.BCryptGenerateSymmetricKey(
            h_alg, ctypes.byref(h_key), None, 0, key, len(key), 0)
        if st != 0:
            raise RuntimeError(f"BCryptGenerateSymmetricKey failed: {st:#x}")
        try:
            iv_buf = ctypes.create_string_buffer(iv, len(iv))
            out_buf = ctypes.create_string_buffer(len(data))
            n = ctypes.c_ulong(0)
            st = _bcrypt.BCryptDecrypt(
                h_key, data, len(data), None, iv_buf, len(iv),
                out_buf, len(out_buf), ctypes.byref(n), 0)
            if st != 0:
                raise RuntimeError(f"BCryptDecrypt failed: {st:#x}")
            return out_buf.raw[: n.value]
        finally:
            _bcrypt.BCryptDestroyKey(h_key)
    finally:
        _bcrypt.BCryptCloseAlgorithmProvider(h_alg, 0)


# ---------------------------------------------------------------- wxSQLite3 crypto
def _modmult(a, b, c, m, s):
    q = s // a
    s = b * (s - a * q) - c * q
    if s < 0:
        s += m
    return s


def generate_initial_vector(page_no: int) -> bytes:
    z = page_no + 1
    initkey = bytearray(16)
    for idx in range(4):
        z = _modmult(52774, 40692, 3791, 2147483399, z)
        initkey[idx * 4: idx * 4 + 4] = struct.pack("<I", z & 0xFFFFFFFF)
    return hashlib.md5(initkey).digest()


def derive_page_key(raw_key: bytes, page_no: int) -> bytes:
    return hashlib.md5(raw_key + struct.pack("<I", page_no) + WXSALT).digest()


def has_plain_header_fragment(page: bytes) -> bool:
    if len(page) < 24:
        return False
    h = page[16:24]
    ps = (h[0] << 8) | h[1]
    if ps == 1:
        ps = 65536
    return (512 <= ps <= 65536 and (ps & (ps - 1)) == 0
            and h[5] == 0x40 and h[6] == 0x20 and h[7] == 0x20)


def decrypt_page(raw_key: bytes, page: bytes, page_no: int) -> bytes:
    data = bytearray(page)
    if page_no == 1 and has_plain_header_fragment(data):
        frag = bytes(data[16:24])
        data[16:24] = data[8:16]
        tail = aes_cbc_decrypt(derive_page_key(raw_key, page_no),
                               generate_initial_vector(page_no), bytes(data[16:]))
        data[16:] = tail
        if bytes(data[16:24]) != frag:
            raise ValueError("key validation failed (header fragment mismatch)")
        data[:16] = SQLITE_HDR
        return bytes(data)
    return aes_cbc_decrypt(derive_page_key(raw_key, page_no),
                           generate_initial_vector(page_no), bytes(data))


def looks_like_sqlite_page1(page: bytes) -> bool:
    if page[:16] != SQLITE_HDR or len(page) < 108:
        return False
    return page[100] in (0x02, 0x05, 0x0A, 0x0D)


def verify_key(raw_key: bytes, page1: bytes) -> bool:
    if len(raw_key) != 16 or len(page1) < PAGE_SZ:
        return False
    try:
        return looks_like_sqlite_page1(decrypt_page(raw_key, page1[:PAGE_SZ], 1))
    except Exception:
        return False


# ---------------------------------------------------------------- paths / discovery
def credentials_base() -> str:
    env = os.environ.get("WX_AGENT_CREDENTIALS_DIR")
    if env:
        return env
    return os.path.join(os.environ.get("LOCALAPPDATA", ""), "wx-agent", "credentials")


def keys_path(account: str) -> str:
    return os.path.join(credentials_base(), "wecom", account, "keys.json")


def find_keys_file() -> str:
    root = os.path.join(credentials_base(), "wecom")
    cands = []
    if os.path.isdir(root):
        for name in os.listdir(root):
            p = os.path.join(root, name, "keys.json")
            if os.path.isfile(p):
                cands.append((os.path.getmtime(p), p))
    if not cands:
        raise RuntimeError(f"No wecom keys.json found under {root}")
    if len(cands) != 1:
        raise RuntimeError("Multiple credential files; confirm the account before continuing.")
    return cands[0][1]


def discover_data_root() -> tuple[str, str]:
    """Return (account_id, data_dir with .db files)."""
    roots = []
    docroot = os.path.join(os.environ.get("USERPROFILE", ""), "Documents", "WXWork")
    if os.path.isdir(docroot):
        roots.append(docroot)
    for drv in "CDEFGH":
        p = f"{drv}:\\WXWork"
        if os.path.isdir(p):
            roots.append(p)
        p2 = f"{drv}:\\"
        if os.path.isdir(p2):
            try:
                for n in os.listdir(p2):
                    if n.lower() in ("wxwork", "企业微信") and os.path.isdir(os.path.join(p2, n)):
                        roots.append(os.path.join(p2, n))
            except OSError:
                pass
    # redirected Documents (e.g. E:\新建文件夹 (3)\WXWork)
    try:
        sh = ctypes.windll.shell32
        buf = ctypes.create_unicode_buffer(260)
        # CSIDL_PERSONAL = 0x05
        if sh.SHGetFolderPathW(None, 0x05, None, 0, buf) == 0:
            rd = os.path.join(buf.value, "WXWork")
            if os.path.isdir(rd):
                roots.append(rd)
    except Exception:
        pass

    candidates = []
    seen = set()
    for root in roots:
        rp = os.path.normcase(os.path.abspath(root))
        if rp in seen:
            continue
        seen.add(rp)
        for name in os.listdir(root):
            acc = os.path.join(root, name)
            for dd in (os.path.join(acc, "Data"), acc):
                if not os.path.isdir(dd):
                    continue
                dbs = [f for f in os.listdir(dd) if f.endswith(".db")
                       and os.path.getsize(os.path.join(dd, f)) >= 4096]
                if "message.db" in dbs and "session.db" in dbs and "user.db" in dbs:
                    candidates.append((name, dd, os.path.getmtime(os.path.join(dd, "message.db"))))
    if not candidates:
        raise RuntimeError("Cannot find WeCom data dir (message.db/session.db/user.db)")
    if len(candidates) != 1:
        raise RuntimeError("Multiple matching account directories; confirm the account before continuing.")
    return candidates[0][0], candidates[0][1]


def collect_db_files(db_dir: str):
    db_files, salt_to_dbs = [], {}
    for root, dirs, files in os.walk(db_dir):
        dirs[:] = [d for d in dirs if d != "-journal"]
        for name in files:
            if not name.endswith(".db"):
                continue
            path = os.path.join(root, name)
            sz = os.path.getsize(path)
            if sz < 4096:
                continue
            with open(path, "rb") as f:
                page1 = f.read(PAGE_SZ)
            if page1[:16] == SQLITE_HDR:
                continue
            rel = os.path.relpath(path, db_dir).replace("\\", "/")
            salt = page1[:16].hex()
            db_files.append((rel, path, sz, salt, page1))
            salt_to_dbs.setdefault(salt, []).append(rel)
    return db_files, salt_to_dbs


# ---------------------------------------------------------------- memory extraction
kernel32 = ctypes.windll.kernel32
MEM_COMMIT = 0x1000
READABLE = {0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80}


class MBI(ctypes.Structure):
    _fields_ = [
        ("BaseAddress", ctypes.c_uint64), ("AllocationBase", ctypes.c_uint64),
        ("AllocationProtect", wt.DWORD), ("_pad1", wt.DWORD),
        ("RegionSize", ctypes.c_uint64), ("State", wt.DWORD),
        ("Protect", wt.DWORD), ("Type", wt.DWORD), ("_pad2", wt.DWORD),
    ]


def read_mem(handle, addr, size):
    buf = ctypes.create_string_buffer(size)
    n = ctypes.c_size_t(0)
    if kernel32.ReadProcessMemory(handle, ctypes.c_uint64(addr), buf, size, ctypes.byref(n)):
        return buf.raw[: n.value]
    return None


def enum_regions(handle):
    regs = []
    addr = 0
    mbi = MBI()
    while addr < 0x7FFFFFFFFFFF:
        if kernel32.VirtualQueryEx(handle, ctypes.c_uint64(addr), ctypes.byref(mbi),
                                   ctypes.sizeof(mbi)) == 0:
            break
        if (mbi.State == MEM_COMMIT and mbi.Protect in READABLE
                and 0 < mbi.RegionSize < 500 * 1024 * 1024):
            regs.append((mbi.BaseAddress, mbi.RegionSize))
        nxt = mbi.BaseAddress + mbi.RegionSize
        if nxt <= addr:
            break
        addr = nxt
    return regs


def get_pids():
    r = subprocess.run(["tasklist", "/FI", "IMAGENAME eq WXWork.exe", "/FO", "CSV", "/NH"],
                       capture_output=True, text=True)
    pids = []
    for line in r.stdout.strip().split("\n"):
        if not line.strip():
            continue
        p = line.strip('"').split('","')
        if len(p) >= 5:
            try:
                mem = int(p[4].replace(",", "").replace(" K", "").strip() or "0")
                pids.append((int(p[1]), mem))
            except ValueError:
                pass
    pids.sort(key=lambda x: x[1], reverse=True)
    return pids


def read_u32(memory_regions, starts, addr):
    idx = bisect.bisect_right(starts, addr) - 1
    if idx < 0:
        return None
    base, end, data = memory_regions[idx]
    if base <= addr and addr + 4 <= end:
        return struct.unpack_from("<I", data, addr - base)[0]
    return None


def valid_ptr(memory_regions, starts, addr, length=4):
    idx = bisect.bisect_right(starts, addr) - 1
    if idx < 0:
        return False
    base, end, _ = memory_regions[idx]
    return base <= addr and addr + length <= end


def extract_key(db_dir, timeout=180):
    db_files, salt_to_dbs = collect_db_files(db_dir)
    if not db_files:
        raise RuntimeError(f"No encrypted databases found in {db_dir}")
    # one global raw key: verify against the largest db's page 1
    page1_by_salt = {}
    for rel, path, sz, salt, page1 in db_files:
        page1_by_salt.setdefault(salt, (rel, page1, sz))

    def try_key(k):
        if len(k) != 16 or k == b"\x00" * 16 or len(set(k)) < 6:
            return False
        return any(verify_key(k, p1) for _, p1, _ in page1_by_salt.values())

    pids = get_pids()
    if not pids:
        raise RuntimeError("WXWork.exe is not running")
    _out(f"[+] WXWork.exe PIDs: {[p for p, _ in pids]}")

    hex_re = re.compile(b"x'([0-9a-fA-F]{32,192})'")
    found = None
    for pid, _ in pids:
        handle = kernel32.OpenProcess(0x0010 | 0x0400, False, pid)
        if not handle:
            continue
        _out(f"[+] scanning PID {pid} ...")
        try:
            regions = enum_regions(handle)
            _out(f"[+] readable regions: {len(regions)}")

            # Strategy 1: x'...' hex pattern
            for base, size in regions:
                data = read_mem(handle, base, size)
                if not data:
                    continue
                for m in hex_re.finditer(data):
                    hs = m.group(1).decode()
                    cands = []
                    if len(hs) == 32:
                        cands.append(hs)
                    elif len(hs) == 64:
                        cands += [hs[:32], hs[32:]]
                    elif len(hs) == 96:
                        cands += [hs[:32], hs[-32:], hs[32:64]]
                    for hx in cands:
                        k = bytes.fromhex(hx)
                        if try_key(k):
                            found = k
                            break
                    if found:
                        break
                if found:
                    break

            # Strategy 2: cipher struct scan
            if not found:
                memory_regions, starts = [], []
                for base, size in regions:
                    data = read_mem(handle, base, size)
                    if data:
                        memory_regions.append((int(base), int(base) + len(data), data))
                        starts.append(int(base))
                page_sizes = {512, 1024, 2048, 4096, 8192, 16384, 32768, 65536}
                t0 = time.time()
                for base, end, data in memory_regions:
                    if time.time() - t0 > timeout:
                        _out("[!] struct scan timeout")
                        break
                    max_off = len(data) - 0x40
                    off = 0
                    while 0 <= off < max_off:
                        flag0, flag4 = struct.unpack_from("<II", data, off)
                        if flag0 in (1, 2) and flag4 in (1, 2, 4096, 8192, 16384):
                            cipher_addr = base + off
                            ps_holder = read_u32(memory_regions, starts, cipher_addr + 0x30)
                            if ps_holder and valid_ptr(memory_regions, starts, ps_holder, 8):
                                ps_obj = read_u32(memory_regions, starts, ps_holder + 4)
                                if ps_obj and valid_ptr(memory_regions, starts, ps_obj + 0x24, 4):
                                    ps = read_u32(memory_regions, starts, ps_obj + 0x24)
                                    if ps in page_sizes:
                                        k = data[off + 8: off + 24]
                                        if try_key(k):
                                            found = k
                                            break
                        off += 4
                    if found:
                        break
        finally:
            kernel32.CloseHandle(handle)
        if found:
            break

    if not found:
        raise RuntimeError("Failed to extract WeCom key from WXWork.exe memory")
    _out(f"[+] key found: {found.hex()[:12]}... (16 bytes, verified against databases)")

    # Build keys.json in the agreed format (db_root + keys, forward slashes, enc_key only)
    keys = {}
    for rel, path, sz, salt, page1 in db_files:
        keys[rel] = {"enc_key": found.hex()}
    return found, db_dir, keys


# ---------------------------------------------------------------- commands
def cmd_extract(args):
    account, db_dir = discover_data_root()
    _out(f"[+] account: {account}")
    _out(f"[+] db dir: {db_dir}")
    raw, db_dir, keys = extract_key(db_dir)
    payload = {"db_root": db_dir, "keys": keys}
    path = keys_path(account)
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "w", encoding="utf-8") as f:
        json.dump(payload, f, indent=2, ensure_ascii=False)
    _out(f"[+] keys saved to {path} ({len(keys)} databases, one global raw key)")
    return 0


def load_keys(path):
    with open(path, encoding="utf-8") as f:
        d = json.load(f)
    if "db_root" in d and "keys" in d:
        return d["db_root"], d["keys"]
    raise RuntimeError("Unrecognized keys.json format")


def cmd_verify(args):
    path = args.keys or find_keys_file()
    db_root, keys = load_keys(path)
    got = {}
    for rel, info in keys.items():
        p = os.path.join(db_root, rel.replace("/", os.sep))
        if not os.path.isfile(p):
            got[rel] = False
            continue
        with open(p, "rb") as f:
            page1 = f.read(PAGE_SZ)
        k = bytes.fromhex(info["enc_key"])
        got[rel] = verify_key(k, page1)
    ok = sum(got.values())
    for rel, v in got.items():
        _out(f"  {'OK ' if v else 'BAD'} {rel}")
    _out(f"[+] verify: {ok}/{len(got)} databases")
    return 0 if ok == len(got) else 1


def cmd_decrypt(args):
    path = args.keys or find_keys_file()
    db_root, keys = load_keys(path)
    out_dir = args.cache
    total = ok = 0
    for rel, info in keys.items():
        src = os.path.join(db_root, rel.replace("/", os.sep))
        dst = os.path.join(out_dir, rel.replace("/", os.sep))
        if not os.path.isfile(src):
            _out(f"  MISS {rel}")
            continue
        total += 1
        try:
            k = bytes.fromhex(info["enc_key"])
            sz = os.path.getsize(src)
            npages = (sz + PAGE_SZ - 1) // PAGE_SZ
            os.makedirs(os.path.dirname(dst), exist_ok=True)
            with open(src, "rb") as fin, open(dst, "wb") as fout:
                for pno in range(1, npages + 1):
                    page = fin.read(PAGE_SZ)
                    if not page:
                        break
                    if len(page) < PAGE_SZ:
                        page += b"\x00" * (PAGE_SZ - len(page))
                    fout.write(decrypt_page(k, page, pno))
            ok += 1
        except Exception as e:
            _out(f"  FAIL {rel}: {e}")
    _out(f"[+] decrypt: {ok}/{total} databases -> {out_dir}")
    return 0 if ok == total else 1


def _connect_ro(path):
    import sqlite3
    return sqlite3.connect(f"file:{path}?mode=ro", uri=True)


def cmd_list(args):
    sess = os.path.join(args.cache, "session.db")
    user = os.path.join(args.cache, "user.db")
    names = {}
    if os.path.isfile(user):
        try:
            with _connect_ro(user) as c:
                tabs = [r[0] for r in c.execute("SELECT name FROM sqlite_master WHERE type='table'")]
                for t in tabs:
                    cols = [r[1] for r in c.execute(f'PRAGMA table_info("{t}")')]
                    if "user_id" in cols and any(x in cols for x in ("name", "nick_name", "username")):
                        ncol = "name" if "name" in cols else ("nick_name" if "nick_name" in cols else "username")
                        for uid, nm in c.execute(f'SELECT "user_id","{ncol}" FROM "{t}" LIMIT 5000'):
                            names[str(uid)] = nm
        except Exception:
            pass
    with _connect_ro(sess) as c:
        tabs = [r[0] for r in c.execute("SELECT name FROM sqlite_master WHERE type='table'")]
        _out(f"[+] session tables: {tabs}")
        for t in tabs:
            cols = [r[1] for r in c.execute(f'PRAGMA table_info("{t}")')]
            _out(f"  {t}: {cols}")
    return 0


def cmd_messages(args):
    db = os.path.join(args.cache, "message.db")
    with _connect_ro(db) as c:
        tabs = [r[0] for r in c.execute("SELECT name FROM sqlite_master WHERE type='table'")]
        _out(f"[+] message tables: {tabs}")
        for t in tabs:
            cols = [r[1] for r in c.execute(f'PRAGMA table_info("{t}")')]
            n = c.execute(f'SELECT COUNT(*) FROM "{t}"').fetchone()[0]
            _out(f"  {t}: {n} rows, cols={cols}")
    return 0


def main():
    ap = argparse.ArgumentParser(description="WeCom 5.x local database reader")
    sub = ap.add_subparsers(dest="cmd", required=True)
    sub.add_parser("extract", help="extract key from WXWork.exe memory and save keys.json")
    v = sub.add_parser("verify", help="verify saved key against databases")
    v.add_argument("--keys", default=None)
    d = sub.add_parser("decrypt", help="decrypt databases into cache")
    d.add_argument("--keys", default=None)
    d.add_argument("--cache", required=True)
    l = sub.add_parser("list", help="inspect session table schema")
    l.add_argument("--cache", required=True)
    m = sub.add_parser("messages", help="inspect message table schema")
    m.add_argument("--cache", required=True)
    args = ap.parse_args()
    return {"extract": cmd_extract, "verify": cmd_verify, "decrypt": cmd_decrypt,
            "list": cmd_list, "messages": cmd_messages}[args.cmd](args)


if __name__ == "__main__":
    sys.exit(main())
```

---

## 7. 执行步骤

以下命令均在保存脚本的同一目录执行。按账号类型只走 7.1 或 7.2 其中一条。

### 7.1 个人微信

**第 1 步：确认微信在运行**

```bash
tasklist /FI "IMAGENAME eq Weixin.exe"
```

应看到 `Weixin.exe` 进程。若为空，先让用户登录微信，再继续。

**第 2 步：提取密钥并生成 keys.json**

```bash
python wx_read.py extract
```

观察输出：

```
[+] account: <账号ID>
[+] db dir: <...>\xwechat_files\<账号ID>\db_storage
[+] credentials dir: <...>\wx-agent\credentials\personal\<账号ID>
[+] 20 databases, 20 distinct salts
[+] Weixin.exe PID=... (...MB)
[+] scanning ... readable regions
[+] Config.Cipher occurrences: ...
[+] scan stats: {... 'matched': 20}
[+] keys saved to <...>\personal\<账号ID>\keys.json (20/20 databases)
```

要点：`matched` 与最后括号里的比值必须等于数据库总数。若为 `No HMAC-verified key found`，说明权限不足或微信版本不符，见第 9 节。

**第 3 步：校验密钥可用**

```bash
python wx_read.py verify
```

期望输出：

```
[+] verified N/N keys against database page 1
```

若出现 `HMAC mismatch`，说明部分密钥错误，重新执行第 2 步（必要时先重启微信）。

**第 4 步：端到端自证（解密 + 读取会话）**

```bash
python wx_read.py decrypt
python wx_read.py list --since <今天减 7 天的日期，如 2026-11-25>
```

（`--since` 请按当天日期填写，不要照抄示例日期。）

期望：`decrypted N/N databases`，且 `list` 能打印出若干会话及消息数。

**第 5 步：清理明文缓存**

验证完成后删除脚本目录下的 `decrypted_cache` 文件夹（解密后的明文聊天数据）。`keys.json` 保留，它是下游插件需要的产物。

```bash
# Windows 命令提示符：
rmdir /S /Q decrypted_cache
```

### 7.2 企业微信

**第 1 步：确认企业微信在运行**

```bash
tasklist /FI "IMAGENAME eq WXWork.exe"
```

应看到 `WXWork.exe` 进程（通常多个）。若为空，先让用户登录企微。

**第 2 步：提取密钥并生成 keys.json**

```bash
python wecom_read.py extract
```

观察输出：

```
[+] account: <账号ID>
[+] db dir: <...>\WXWork\<账号ID>\Data
[+] WXWork.exe PIDs: [...]
[+] scanning PID ...
[+] readable regions: ...
[+] key found: xxxxxxxx... (16 bytes, verified against databases)
[+] keys saved to <...>\wx-agent\credentials\wecom\<账号ID>\keys.json (14 databases, one global raw key)
```

要点：`key found` 那行的 16 bytes 表示找到的是全局 raw key；`(14 databases, one global raw key)` 中数据库数以本机为准。若报 `Failed to extract WeCom key from WXWork.exe memory`，见第 9 节。

**第 3 步：校验密钥可用**

```bash
python wecom_read.py verify
```

期望输出：

```
[+] verify: N/N databases
```

每一行应显示 `OK <库名>`。若出现 `BAD`，检查是否选错账号（见第 9 节）。

**第 4 步：端到端自证（解密 + 读取会话）**

```bash
python wecom_read.py decrypt --cache wecom_cache
python wecom_read.py list --cache wecom_cache
```

期望：`decrypt: N/N databases -> wecom_cache`，且 `list` 能打印出会话表结构。这一步证明密钥不仅能通过首页校验，还能真正解开数据库。

**第 5 步：清理明文缓存**

```bash
rmdir /S /Q wecom_cache
```

`keys.json` 保留。

### 7.3 汇报结果

插件复查按账号报告「已验证」「部分可用」「未匹配」或「检查失败」。部分可用时列出未通过的数据库；发现可直接连接的已有凭据时，引导用户回到插件确认连接。汇报中不包含密钥值。

独立流程向用户报告：

- `keys.json` 的完整绝对路径；
- `verify` 与 `decrypt` 的命中比值；
- `list` 的读取结果；
- 是否因账号或凭据文件存在多个候选而停止，哪些项目仍待用户确认；
- 本次走的是个微还是企微路线。

---

## 8. 验收清单

智能体在交付前逐项自查：

- [ ] 走的是正确路线：个微用 `wx_read.py` 写 `personal`，企微用 `wecom_read.py` 写 `wecom`。
- [ ] `keys.json` 存在于 `<凭据根目录>\<账号类型>\<账号ID>\keys.json`，路径与第 4.1 节规则一致。
- [ ] 用文本方式打开该文件，顶层只有 `db_root` 与 `keys`；`keys` 内路径为正斜杠；每项只有 `enc_key`。
- [ ] 个微 `enc_key` 为 64 位 hex 且每库不同；企微 `enc_key` 为 32 位 hex 且全库相同。
- [ ] `verify` 输出 `N/N`，无失败项。
- [ ] `decrypt` 输出 `N/N`。
- [ ] `list` 输出非空结果。
- [ ] 明文缓存（`decrypted_cache` 或 `wecom_cache`）已删除。
- [ ] 若环境变量 `WX_AGENT_CREDENTIALS_DIR` 有值，确认文件确实写在其指向的目录下，而非默认路径。

---

## 9. 故障排查

**个微（wx_read.py）**

| 现象 | 原因 | 处理 |
|---|---|---|
| `Weixin.exe is not running` | 微信未登录或已退出 | 让用户登录微信并保持运行，重跑 |
| `No WeChat 4.x account found` | 数据目录不在扫描范围内 | 用 `--data-root` 指定 `xwechat_files` 目录 |
| 提示多个账号或多个凭据文件 | 独立流程无法唯一确定目标 | 暂停并请用户确认；插件复查只使用会话清单 |
| `No HMAC-verified key found` | 权限不足 / 微信版本的内存结构不同 | 用管理员终端重试；确认微信 4.x；重启微信后重试 |
| `Config.Cipher occurrences: 0` | 微信进程内没有该结构（版本不符或未完全启动） | 重启微信、确保所有进程退出后再启动 |
| `BCrypt... failed` | 脚本被改动导致函数签名错误 | 重新从本文第 5 节复制原始脚本，不要改动 `argtypes` 部分 |
| 部分库 `HMAC mismatch` | 微信运行中密钥发生轮换 | 重启微信后重新 `extract` |
| 微信升级后全部失败 | 内存结构随版本变化 | 重新执行 `extract`；若仍失败需更新脚本的内存偏移 |

**企微（wecom_read.py）**

| 现象 | 原因 | 处理 |
|---|---|---|
| `WXWork.exe is not running` | 企微未登录或已退出 | 让用户登录企微并保持运行，重跑 |
| `Cannot find WeCom data dir` | 数据目录不在扫描范围内（重定向到非常规位置） | 确认 `文档\WXWork\<账号ID>\Data` 是否存在，必要时手动指定数据目录 |
| `Failed to extract WeCom key` | 权限不足 / 企微版本的内存结构变化 / 客户端尚未实际读写数据库 | 用管理员终端重试（最多重试 2 次）；确认企微 5.x；让客户端打开一次聊天后重试 |
| `verify` 出现 `BAD` | 当前凭据与数据库未验证匹配 | 记录未通过项，核对账号归属 |
| 部分库解不开 | 个别库的全局 key 匹配异常 | 脚本会对已知 key 做交叉验证；仍失败则反馈给脚本维护者 |
| 企微升级后失败 | 内存结构或 wxSQLite3 参数随版本变化 | 重新 `extract`；若仍失败需更新脚本的扫描特征 |

---

## 10. 合规与安全

这一部分必须遵守：

- **只用于查本人账号。** 查家人、同事、离职员工的聊天，在国内违反《个人信息保护法》，情节严重的可构成侵犯公民个人信息罪。
- **企微属于企业数据。** 除"本人账号"外，还要确认公司制度是否允许导出 / 分析企业微信内容；公司电脑、公司分配的账号尤其要先确认授权。聊天内容只给本机用户本人，不要发到群里或共享。
- **明文不要外传。** `keys.json`、明文缓存、导出的 txt/md 都是敏感数据，不要放网盘、公司共享盘或在线知识库，也不要整份贴给联网的 AI。
- **只用只读方案。** 不要用注入 DLL、修改客户端文件的工具，那类做法容易触发风控甚至封号。本流程只调用 `ReadProcessMemory` 只读打开进程、只读打开数据库，不写回客户端数据目录。
- **验证后清理明文。** 保留 `keys.json` 供插件使用，删除明文缓存（`decrypted_cache` / `wecom_cache`）。

---

## 11. 附：为什么文件名是 keys.json

上游开源工具 `wechat-cli` 默认写 `config.json` 与 `all_keys.json`，保存位置是 `~/.wechat-cli/`。本流程按团队约定做了两处调整：**文件名固定为 `keys.json`**，**保存到 `wx-agent` 的凭据目录，并按账号类型（个微 `personal` / 企微 `wecom`）+ 账号 ID 分目录**。下游插件依赖这一约定，请勿改名或改目录结构。个微与企微脚本虽然实现不同，但都遵守这一产物约定。
