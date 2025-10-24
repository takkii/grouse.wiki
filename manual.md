<div align="center"><img src="https://github.com/takkii/grouse/blob/main/images/grouse.gif" alt="grouse image" title="logo"></div>
<div align="center"><h2>雷鳥</h2></div>


```ruby
require 'nym'

# Use .env, nyasocon_sun_pg_win
@version = CoreNYM.version

# Tokyo timezone
@himekuri = CoreNYM.koyomi

# libgroonga version in pgroonga
@pg_version = CoreNYM.pg_version

# use case .gemspec
CoreNYM.gem_version

# grouse version
CoreNYM.core_version
```

```ruby
require 'grouse'

# ipaddress(v4)
eq_socket
list_socket
udp_socket
```

※ Rubyの欠片をまとめ、ライブラリ化しました。

GitHub/[nym.rb](https://github.com/takkii/grouse/blob/main/lib/nym.rb) | [grouse.rb](https://github.com/takkii/grouse/blob/main/lib/grouse.rb)