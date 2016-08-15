项目从 [709f931][0] 开始改为使用 UCI 配置各项功能  
项目在 [2c8d01a][1] 时修改了 UCI 配置文件的结构  

当前的UCI配置文件根据类型分为四节

####global 全局设置

 Option           | Description
 -----------------|-----------------------------------
 global_server    | 全局服务器, 值为具体的servers节的名称, 如果为 `nil` 则停用SS
 udp_relay_server | 可选, 值为具体的servers节的名称, `same` 表示使用`global_server`

####servers 服务器配置(可以有多个)

 Option           | Description
 -----------------|-----------------------------------
 alias            | 可选, 服务器别名, 用于在服务器选择列表中显示
 auth             | 一次验证开关 `[0.关闭 1.开启]`, 需要服务端同时支持此功能
 server           | 服务器IP地址
 server_port      | 服务器端口
 local_port       | 本地端口
 timeout          | 连接超时
 password         | 密码
 encrypt_method   | [加密方式][3], 当使用 `polarssl` 加密库时有部分加密方式不支持

####port_forward 端口转发

 Option           | Description
 -----------------|-----------------------------------
 enable           | 开关 `[0.关闭 1.开启]`
 local_port       | 本地端口
 destination      | 目标地址, 注意是 `addr:port` 的格式

####access_control 访问控制 ([参考链接][4])

 Option           | Description
 -----------------|-----------------------------------
 wan_bp_list      | 被忽略IP列表, 可使用CHNRoute格式的文件或者`/dev/null`
 wan_bp_ips       | 额外被忽略的WAN IP, 设置多个时使用 `add_list` 选项
 wan_fw_ips       | 强制走代理的WAN IP, 设置多个时使用 `add_list` 选项
 lan_ifaces       | 内网接口名称, 多个值使用空格隔开
 lan_target       | 内网默认代理类型, [SS_SPEC_WAN_AC.正常代理 RETURN.直接连接 SS_SPEC_WAN_FW.全局代理]
 ipt_ext          | iptables 的附加参数, 请小心设置

####lan_hosts 内网主机 ([参考链接][4])

 Option           | Description
 -----------------|-----------------------------------
 enable           | 是否启用此条规则 `[0.关闭 1.开启]`
 host             | 主机 IP
 type             | 代理类型, `[b.直接连接 g.全局代理 n.正常代理]`

  [0]: https://github.com/aa65535/openwrt-shadowsocks/commit/709f931
  [1]: https://github.com/aa65535/openwrt-shadowsocks/commit/2c8d01a
  [2]: http://wiki.openwrt.org/doc/uci
  [3]: https://github.com/shadowsocks/openwrt-shadowsocks/wiki/Encrypt-method
  [4]: https://github.com/shadowsocks/openwrt-shadowsocks/wiki/LuCI-Access-Control

