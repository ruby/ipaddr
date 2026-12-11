1.3.2
-----

- Preserve clone hooks for unfrozen IPAddr [\#155](https://github.com/ruby/ipaddr/pull/155) ([knu](https://github.com/knu))
- Fix FrozenError when a frozen IPAddr returns a new address [\#153](https://github.com/ruby/ipaddr/pull/153) ([bardrop](https://github.com/bardrop))
- Reject zone IDs in netmask strings [\#150](https://github.com/ruby/ipaddr/pull/150) ([mokshupadhyay](https://github.com/mokshupadhyay))
- Reject a netmask that has its own prefix length [\#146](https://github.com/ruby/ipaddr/pull/146) ([bardrop](https://github.com/bardrop))
- Add IPAddr.netmask to build a netmask string from a prefix length and address family [\#117](https://github.com/ruby/ipaddr/pull/117) ([PharaohKJ](https://github.com/PharaohKJ))
- Avoid quadratic backtracking in numeric prefix validation [\#140](https://github.com/ruby/ipaddr/pull/140) ([imoshkinlocal](https://github.com/imoshkinlocal))
- Drop the zone ID when IPAddr#native returns an IPv4 address [\#142](https://github.com/ruby/ipaddr/pull/142) ([bardrop](https://github.com/bardrop))

1.3.1
-----

- Add IPAddr#unspecified? predicate [\#139](https://github.com/ruby/ipaddr/pull/139) ([moshemalawach](https://github.com/moshemalawach))
- Accept valid compressed IPv6 addresses that are currently rejected [\#136](https://github.com/ruby/ipaddr/pull/136) ([datibbaw](https://github.com/datibbaw))
- Allow -, . and ~ in IPv6 zone IDs [\#132](https://github.com/ruby/ipaddr/pull/132) ([wleeaf](https://github.com/wleeaf))
- Add IPAddr#to_bits [\#131](https://github.com/ruby/ipaddr/pull/131) ([taketo1113](https://github.com/taketo1113))
- Warn on bracketed IPv6 address with a prefix length [\#130](https://github.com/ruby/ipaddr/pull/130) ([taketo1113](https://github.com/taketo1113))
- Add IPAddr#to_hex [\#126](https://github.com/ruby/ipaddr/pull/126) ([datibbaw](https://github.com/datibbaw))

1.3.0
-----

- Respect explicit families for bracketed and scoped IPv6 addresses [\#128](https://github.com/ruby/ipaddr/pull/128) ([ac1982](https://github.com/ac1982))
- Append the zone ID after compressing the address in IPAddr#to_s [\#127](https://github.com/ruby/ipaddr/pull/127) ([afurm](https://github.com/afurm))
- Fix false positives in private?/link_local?/multicast?/link_local_multicast? for supernets of the target address blocks [\#125](https://github.com/ruby/ipaddr/pull/125) ([taketo1113](https://github.com/taketo1113))
- Fix link_local_multicast? mask for IPv4-mapped addresses [\#123](https://github.com/ruby/ipaddr/pull/123) ([carlosdanielpohlod](https://github.com/carlosdanielpohlod))
- extra multicast/unicast predicates [\#114](https://github.com/ruby/ipaddr/pull/114) ([HoneyryderChuck](https://github.com/HoneyryderChuck))
  - Add `#multicast?` / `#link_local_multicast?`

1.2.9
-----

- Fix IPAddr#== returning true when compared with nil for 0.0.0.0 and :: [\#76](https://github.com/ruby/ipaddr/pull/76) ([taketo1113](https://github.com/taketo1113))
- Fix IPAddr#private?, #link_local? and #loopback? incorrectly matching public IPv6 addresses as IPv4-mapped [\#106](https://github.com/ruby/ipaddr/pull/106) ([jarthod](https://github.com/jarthod))
- Follow-up fix for InvalidAddressError messages [\#92](https://github.com/ruby/ipaddr/pull/92) ([taketo1113](https://github.com/taketo1113))

1.2.8
-----

- Fix InvalidAddressError message [\#70](https://github.com/ruby/ipaddr/pull/70) ([ishikawa999](https://github.com/ishikawa999))
- Remove warning by asserting its presence [\#87](https://github.com/ruby/ipaddr/pull/87) ([etiennebarrie](https://github.com/etiennebarrie))
- Fix #ipv4_compat returning invalid prefix [\#86](https://github.com/ruby/ipaddr/pull/86) ([taketo1113](https://github.com/taketo1113))
- Add IPAddr#+/- [\#71](https://github.com/ruby/ipaddr/pull/71) ([taketo1113](https://github.com/taketo1113))
- Drop support for Ruby 2.3 [\#79](https://github.com/ruby/ipaddr/pull/79) ([taketo1113](https://github.com/taketo1113))

1.2.7
-----

- Add `IPAddr#to_json/as_json` [\#77](https://github.com/ruby/ipaddr/pull/77) ([taketo1113](https://github.com/taketo1113))
- Consider IPv4-mapped IPv6 addresses link local/loopback if IPV4 address is private [\#65](https://github.com/ruby/ipaddr/pull/65) ([Earlopain](https://github.com/Earlopain))
- Fix broken exception messages [\#64](https://github.com/ruby/ipaddr/pull/64) ([lrandall-godaddy](https://github.com/lrandall-godaddy))
- ntop: Measure address size in bytes [\#61](https://github.com/ruby/ipaddr/pull/61) ([hanazuki](https://github.com/hanazuki))
- String\#split seems to be faster than capturing digits with Regexp [\#50](https://github.com/ruby/ipaddr/pull/50) ([amatsuda](https://github.com/amatsuda))
- Prefer String\#start\_with? over Regexp.match [\#49](https://github.com/ruby/ipaddr/pull/49) ([amatsuda](https://github.com/amatsuda))
- Add IPAddr\#wildcard\_mask [\#44](https://github.com/ruby/ipaddr/pull/44) ([taketo1113](https://github.com/taketo1113))
- Add IPAddr.cidr to return ip address in cidr notation [\#23](https://github.com/ruby/ipaddr/pull/23) ([beanieboi](https://github.com/beanieboi))

1.2.6
-----

- Consider IPv4-mapped IPv6 addresses private if IPv4 address is private [\#57](https://github.com/ruby/ipaddr/pull/57) ([jeremyevans](https://github.com/jeremyevans))
- Improve performance of include? by 5-10x [\#47](https://github.com/ruby/ipaddr/pull/47) ([skipkayhil](https://github.com/skipkayhil))

1.2.5
-----

- No user-visible changes for gem users

1.2.4
-----

- Fix exception calling `to_range' after `freeze' - fix \#35 [\#36](https://github.com/ruby/ipaddr/pull/36) ([esparta](https://github.com/esparta))
- IPAddr\#native must also coerce `@mask_addr` [\#34](https://github.com/ruby/ipaddr/pull/34) ([casperisfine](https://github.com/casperisfine))
- Expose IPAddr::VERSION [\#33](https://github.com/ruby/ipaddr/pull/33) ([casperisfine](https://github.com/casperisfine))

1.2.3
-----

- Ruby 2.3 is the minimum supported version
- Follow the license change in Ruby and add BSD-2-Clause
- Make the parser a bit stricter [Bug #15832](https://bugs.ruby-lang.org/issues/15832)
  - Disallow leading zeros and extra slashes in mask
- Make IPAddr#include? consider range of argument [Bug #14119](https://bugs.ruby-lang.org/issues/14119)
- Support zone identifiers in IPv6 addresses [Feature #10911](https://bugs.ruby-lang.org/issues/10911)
- Fix include? and ipv4_mapped (https://github.com/ruby/ipaddr/pull/31)

1.2.2
-----

- Include the input in the message when raising InvalidAddressError [Feature #5987] (https://bugs.ruby-lang.org/issues/5987)

1.2.1
-----

- Enable frozen_string_literal and do a bit of code cleanup

1.2.0
-----

- Add `IPAddr#link_local?` [Feature #10912](https://bugs.ruby-lang.org/issues/10912)
- Add `IPAddr#private?` [Feature #11666](https://bugs.ruby-lang.org/issues/11666)
- Add `IPAddr#loopback?`
- IPAddr.new now rejects invalid address mask. [Bug #13399]
- Warn that `IPAddr#ipv4_compat` and `#ipv4_compat?` are deprecated [Bug #13769]

1.1.0
-----

- Add IPAddr#prefix

1.0.0
-----

- Initial release as gem extracted from ruby 2.4.1.
