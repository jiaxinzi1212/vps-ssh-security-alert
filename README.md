# VPS SSH 登录钉钉安全提醒

适用于 **Debian / Ubuntu + OpenSSH + PAM**。通过 SSH 成功打开会话时，异步发送钉钉群机器人通知：服务器、登录账号、来源 IP、地理归属、运营商 / ASN、可信 IP 白名单判断、北京时间。

> **告警≠入侵结论**：标记为“陌生公网 IP”仅表示来源**不在手工白名单**；白名单 IP 也不保证登录者就是本人。工具只告警，不会封禁地址、修改 SSH 认证策略或替代 fail2ban、审计日志。

## 安装或升级

```bash
(set -e; f=$(mktemp); trap 'rm -f "$f"' EXIT
curl -fsSL --retry 3 https://raw.githubusercontent.com/jiaxinzi1212/vps-ssh-security-alert/1bce5aee6ef51078c6bb862c640f8b3db3c3c1c6/install-ssh-dingtalk.sh -o "$f"
echo "6032fa4a03ae66ab76dd54a691715ee168a89c84e2bcaf1f046a0d06d6ac814d  $f" | sha256sum -c -
bash -n "$f"
if [ "$(id -u)" = 0 ]; then bash "$f"; else sudo bash "$f"; fi)
```

首次安装按提示填写机器人 Webhook、可选加签密钥、关键词、机器名及可选白名单。升级自动保留原配置。安装器会备份并按需添加一条可选 PAM 会话钩子，不重启 SSH。安装结束发送一条测试消息。保留原窗口，另开 SSH 会话验证。

钉钉 Markdown 标题按机器名匹配国旗。绿色表示匹配常用来源，橙色表示没有白名单，红色表示来源需核实。测试消息单独标记。登录账号和来源 IP 优先显示。

## 管理常用 IP

> 下列 `203.0.113.10` 是文档示例地址，**请替换为你自己的实际 SSH 来源 IP**。未知 IP 不能自动加入白名单，尤其不能自动相信“首次 SSH 登录来源”。

```bash
# 查看白名单
sudo python3 /usr/local/sbin/ssh-login-dingtalk.py trust list

# 将确认为自己使用的固定出口 IP 加白（更推荐单个 IP /32 或 /128）
sudo python3 /usr/local/sbin/ssh-login-dingtalk.py trust add 203.0.113.10 '公司网络'

# Tailscale IPv4 也可以加白，但默认并不自动信任 Tailscale 网段
sudo python3 /usr/local/sbin/ssh-login-dingtalk.py trust add 100.88.208.14 '我的 Tailscale'

# 验证某 IP 是否匹配白名单
sudo python3 /usr/local/sbin/ssh-login-dingtalk.py trust check 203.0.113.10

# 移除旧 IP
sudo python3 /usr/local/sbin/ssh-login-dingtalk.py trust remove 203.0.113.10
```

允许 CIDR 网段，但不建议为动态家庭公网 IP 加过宽的 `/24` 白名单。存在 NAT、代理、VPN、跳板机时，**来源 IP 表示服务器看到的连接出口**，不一定能对应到真实设备。归属地通常也只能近似定位，不能精确定位个人位置。

## 日志与测试

```bash
sudo python3 /usr/local/sbin/ssh-login-dingtalk.py test
sudo journalctl -t ssh-login-dingtalk -n 30 --no-pager
```

安装后文件：

- `/usr/local/sbin/ssh-login-dingtalk.py`：发送器 + 白名单管理；root 所有。
- `/usr/local/sbin/ssh-login-dingtalk-hook.sh`：PAM 异步触发器。
- `/etc/ssh-login-dingtalk.json`：**本机机密文件（权限 0600）**，包含 Webhook、加签密钥、服务器名称、可信 IP 白名单。**绝不上传到 GitHub**。
- `/var/cache/ssh-login-dingtalk/`：公网 IP 归属地缓存（24 小时、仅 root 访问），减少 API 请求。
- `/var/backups/ssh-login-dingtalk/`：原 PAM 配置与旧安装脚本的本地备份，仅 root 访问。

## IP 归属地查询与隐私

新安装默认关闭，升级沿用原设置。开启时仅对**公网 IP**使用 `https://ipwho.is/{IP}` 做 HTTPS 查询，读取国家、地区、城市、运营商、ASN；免费接口可能限流、超时、归属地出错，也不提供免费的威胁信誉评分。查询失败时仍发送 SSH 登录通知。查询会将来源公网 IP 传给第三方服务。如不希望发送此信息：

```bash
sudo python3 /usr/local/sbin/ssh-login-dingtalk.py geo off
# 需要再次开启：... geo on
```

Tailscale / 私网 / 保留地址不会调用公网 IP 归属地查询；也**不会自动加入白名单**。

## 中文服务器名与终端编码（2026-11-23 修复）

如果旧版安装器在填写中文服务器名称后报 `UnicodeEncodeError: surrogates not allowed`，这是 SSH 客户端输入字节编码和 Python UTF-8 保存不匹配。最新版安装器会检测并尝试恢复 GBK/GB18030 输入；仍建议将 ZeeTerm SSH 终端字符集设为 UTF-8。**必须重新上传新版 `install-ssh-dingtalk.sh` 覆盖 VPS 上 `/tmp/install-ssh-dingtalk.sh` 再执行**，仅重复执行旧文件无效。遇到不可识别的编码时，安装会停止并给出中文提示，不会将异常字符保存到配置。

安装器会先保存配置，成功后才插入 SSH PAM 钩子，所以旧版配置保存失败不会修改 SSH 登录行为。WebHook 与加签密钥仍按原步骤输入，不要在聊天中公开。

## 更新与卸载

保留本机凭据、IP 白名单情况下重复运行最新版安装器即可。强制重新输入机器人信息（仍保留原可信 IP）：

```bash
sudo bash /tmp/install-ssh-dingtalk.sh --reconfigure
```

停用并移除 PAM 触发器（**保留**本机密钥、可信 IP）：

```bash
sudo bash /tmp/install-ssh-dingtalk.sh --uninstall
```

钉钉群机器人对消息发送有频率限制（通常每分钟 20 条）；此工具对每次真实 SSH 会话打开都尝试发送，没有隐式合并，因此高频登录时可能遇到钉钉限流。`sshd` 的 SFTP/SCP 会话也可能触发 `open_session`。3X-UI **网页后台登录**不在这个工具的监控范围内。**登录失败**也不会触发此版本通知。

## 凭据保护

- 必须是个人账号下的 **Private** 仓库，并且没有额外的 Collaborators。
- 检查 `Settings → Collaborators`；GitHub App / OAuth 第三方应用可能另有授权访问，请检查自己授予过的仓库权限。
- Webhook / 加签密钥、真实 IP 白名单、任何服务器凭据或 SSH 私钥都不应进入代码仓库，**即使是私人仓库**。

