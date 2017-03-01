当前的UCI配置文件根据类型可分为六类

####general 全局设置

 Option           | Description
 -----------------|-----------------------------------
 startup_delay    | 自启动延迟时间（秒）

####transparent_proxy 透明代理

 Option           | Description
 -----------------|-----------------------------------
 main_server      | 主服务器, 值为具体的 servers 节的名称, 如果为 `nil` 则停用透明代理
 udp_relay_server | UDP 服务器, 选择后可启用 UDP 代理功能, `same` 表示使用 `main_server`
 local_port       | 透明代理所使用的本地端口
 mtu              | 当前网络的 MTU 值

####socks5_proxy SOCKS5 代理

 Option           | Description
 -----------------|-----------------------------------
 server           | 服务器, 值为具体的 servers 节的名称, 如果为 `nil` 则停用 SOCKS5 代理
 local_port       | SOCKS5 代理所使用的本地端口
 mtu              | 当前网络的 MTU 值

####port_forward 端口转发

 Option           | Description
 -----------------|-----------------------------------
 server           | 服务器, 值为具体的 servers 节的名称, 如果为 `nil` 则停用端口转发
 local_port       | 端口转发所使用的本地端口
 destination      | 目标地址, 注意是 `addr:port` 的格式
 mtu              | 当前网络的 MTU 值

####servers 服务器配置

 Option           | Description
 -----------------|-----------------------------------
 alias            | 可选, 服务器别名, 用于在服务器选择列表中显示
 auth             | 一次验证开关 `[0.关闭 1.开启]`, 需要服务端同时支持此功能
 server           | 服务器 IP 地址
 server_port      | 服务器端口
 timeout          | 连接超时
 password         | 密码
 key              | 直接密钥, 为 base64 字符串
 encrypt_method   | [加密方式][3]
 plugin           | [插件名称][5]
 plugin_opts      | [插件参数][5]

####access_control 访问控制 ([参考链接][4])

 Option           | Description
 -----------------|-----------------------------------
 wan_bp_list      | 被忽略 IP 列表, 可使用 CHNRoute 格式的文件或者 `/dev/null`
 wan_bp_ips       | 额外被忽略的 WAN IP, 设置多个时使用 `add_list` 选项
 wan_fw_list      | 强制走代理的 IP 列表, 可以是 `/dev/null`
 wan_fw_ips       | 强制走代理的 WAN IP, 设置多个时使用 `add_list` 选项
 self_proxy       | 路由器自身 TCP 流量是否走 ss 代理 `[0.不使用代理 1.正常代理 2.全局代理]`
 lan_ifaces       | 内网接口名称, 多个值使用空格隔开
 lan_target       | 内网默认代理类型, [SS_SPEC_WAN_AC.正常代理 RETURN.直接连接 SS_SPEC_WAN_FW.全局代理]
 ipt_ext          | iptables 的附加参数, 请小心设置

####lan_hosts 内网主机 ([参考链接][4])

 Option           | Description
 -----------------|-----------------------------------
 enable           | 是否启用此条规则 `[0.禁用 1.启用]`
 host             | 主机 IP
 type             | 代理类型, `[b.直接连接 g.全局代理 n.正常代理]`

  [2]: http://wiki.openwrt.org/doc/uci
  [3]: https://github.com/shadowsocks/luci-app-shadowsocks/wiki/Encrypt-method
  [4]: https://github.com/shadowsocks/luci-app-shadowsocks/wiki/LuCI-Access-Control
  [5]: https://github.com/shadowsocks/shadowsocks-org/issues/28

