```
================ Perl5 info  ==============
Summary of my perl5 (revision 5 version 22 subversion 0) configuration:

  Platform:
    osname=darwin, osvers=14.3.0, archname=darwin-2level
    uname='darwin dhcp132.gx-m.gaiax.com 14.3.0 darwin kernel version 14.3.0: mon mar 23 11:59:05 pdt 2015; root:xnu-2782.20.48~5release_x86_64 x86_64 '
    config_args='-Dprefix=/Users/karupanerura/.anyenv/envs/plenv/versions/5.22 -de -Dusedevel -A'eval:scriptdir=/Users/karupanerura/.anyenv/envs/plenv/versions/5.22/bin''
    hint=recommended, useposix=true, d_sigaction=define
    useithreads=undef, usemultiplicity=undef
    use64bitint=define, use64bitall=define, uselongdouble=undef
    usemymalloc=n, bincompat5005=undef
  Compiler:
    cc='cc', ccflags ='-fno-common -DPERL_DARWIN -fno-strict-aliasing -pipe -fstack-protector-strong -I/usr/local/include',
    optimize='-O3',
    cppflags='-fno-common -DPERL_DARWIN -fno-strict-aliasing -pipe -fstack-protector-strong -I/usr/local/include'
    ccversion='', gccversion='4.2.1 Compatible Apple LLVM 6.1.0 (clang-602.0.49)', gccosandvers=''
    intsize=4, longsize=8, ptrsize=8, doublesize=8, byteorder=12345678, doublekind=3
    d_longlong=define, longlongsize=8, d_longdbl=define, longdblsize=16, longdblkind=3
    ivtype='long', ivsize=8, nvtype='double', nvsize=8, Off_t='off_t', lseeksize=8
    alignbytes=8, prototype=define
  Linker and Libraries:
    ld='env MACOSX_DEPLOYMENT_TARGET=10.3 cc', ldflags =' -fstack-protector-strong -L/usr/local/lib'
    libpth=/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/../lib/clang/6.1.0/lib /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/lib /usr/local/lib /usr/lib
    libs=-lpthread -lgdbm -ldbm -ldl -lm -lutil -lc
    perllibs=-lpthread -ldl -lm -lutil -lc
    libc=, so=dylib, useshrplib=false, libperl=libperl.a
    gnulibc_version=''
  Dynamic Linking:
    dlsrc=dl_dlopen.xs, dlext=bundle, d_dlsymun=undef, ccdlflags=' '
    cccdlflags=' ', lddlflags=' -bundle -undefined dynamic_lookup -L/usr/local/lib -fstack-protector-strong'


Characteristics of this binary (from libperl):
  Compile-time options: HAS_TIMES PERLIO_LAYERS PERL_DONT_CREATE_GVSV
                        PERL_HASH_FUNC_ONE_AT_A_TIME_HARD PERL_MALLOC_WRAP
                        PERL_NEW_COPY_ON_WRITE PERL_PRESERVE_IVUV
                        PERL_USE_DEVEL USE_64_BIT_ALL USE_64_BIT_INT
                        USE_LARGE_FILES USE_LOCALE USE_LOCALE_COLLATE
                        USE_LOCALE_CTYPE USE_LOCALE_NUMERIC USE_LOCALE_TIME
                        USE_PERLIO USE_PERL_ATOF
  Locally applied patches:
	Devel::PatchPerl 1.30
  Built under darwin
  Compiled at Jun 27 2015 16:13:18
  %ENV:
    PERL_CPANM_OPT="--mirror file:///Users/karupanerura/.minicpan --prompt --mirror http://ftp.ring.gr.jp/pub/lang/perl/CPAN/ --mirror http://cpan.metacpan.org/"
  @INC:
    /Users/karupanerura/.anyenv/envs/plenv/versions/5.22/lib/perl5/site_perl/5.22.0/darwin-2level
    /Users/karupanerura/.anyenv/envs/plenv/versions/5.22/lib/perl5/site_perl/5.22.0
    /Users/karupanerura/.anyenv/envs/plenv/versions/5.22/lib/perl5/5.22.0/darwin-2level
    /Users/karupanerura/.anyenv/envs/plenv/versions/5.22/lib/perl5/5.22.0
    .
================ Module info ==============
DateTime:	1.20
DateTime::TimeZone:	1.93
DateTime::Locale:	0.46
DateTime::Format::Strptime:	1.56
Time::Local:	1.2300
Time::TZOffset:	0.04
Time::Moment:	0.26
Time::Piece:	1.30
Time::Strptime:	0.02_01
===========================================
    # Subtest: GMT(+0000)
    ok 1
    ok 2
    ok 3
    ok 4
    1..4
ok 1 - GMT(+0000)
Benchmark: running dt, dt(cached), pt, tm, tp, tp(cached), ts, ts(cached) for at least 10 CPU seconds...
        dt: 10 wallclock secs ( 9.96 usr +  0.05 sys = 10.01 CPU) @ 2633.17/s (n=26358)
dt(cached): 10 wallclock secs (10.06 usr +  0.07 sys = 10.13 CPU) @ 4375.22/s (n=44321)
        pt: 11 wallclock secs (10.37 usr +  0.06 sys = 10.43 CPU) @ 226980.15/s (n=2367403)
        tm: 10 wallclock secs (10.26 usr +  0.05 sys = 10.31 CPU) @ 1730393.31/s (n=17840355)
        tp: 11 wallclock secs (10.88 usr +  0.07 sys = 10.95 CPU) @ 67386.48/s (n=737882)
tp(cached): 10 wallclock secs (10.03 usr +  0.07 sys = 10.10 CPU) @ 143121.98/s (n=1445532)
        ts: 11 wallclock secs (10.26 usr +  0.09 sys = 10.35 CPU) @ 3461.84/s (n=35830)
ts(cached): 10 wallclock secs ( 9.97 usr +  0.07 sys = 10.04 CPU) @ 148471.81/s (n=1490657)
                Rate     dt     ts dt(cached)    tp tp(cached) ts(cached)   pt    tm
dt            2633/s     --   -24%       -40%  -96%       -98%       -98% -99% -100%
ts            3462/s    31%     --       -21%  -95%       -98%       -98% -98% -100%
dt(cached)    4375/s    66%    26%         --  -94%       -97%       -97% -98% -100%
tp           67386/s  2459%  1847%      1440%    --       -53%       -55% -70%  -96%
tp(cached)  143122/s  5335%  4034%      3171%  112%         --        -4% -37%  -92%
ts(cached)  148472/s  5539%  4189%      3293%  120%         4%         -- -35%  -91%
pt          226980/s  8520%  6457%      5088%  237%        59%        53%   --  -87%
tm         1730393/s 65615% 49885%     39450% 2468%      1109%      1065% 662%    --
    # Subtest: UTC(+0000)
    ok 1
    ok 2
    ok 3
    ok 4
    1..4
ok 2 - UTC(+0000)
Benchmark: running dt, dt(cached), pt, tm, tp, tp(cached), ts, ts(cached) for at least 10 CPU seconds...
        dt: 11 wallclock secs (10.53 usr +  0.09 sys = 10.62 CPU) @ 2482.77/s (n=26367)
dt(cached): 15 wallclock secs (12.45 usr +  0.18 sys = 12.63 CPU) @ 3660.17/s (n=46228)
        pt: 11 wallclock secs ( 9.97 usr +  0.09 sys = 10.06 CPU) @ 202598.81/s (n=2038144)
        tm: 13 wallclock secs (10.78 usr +  0.12 sys = 10.90 CPU) @ 1624694.31/s (n=17709168)
        tp: 12 wallclock secs (10.62 usr +  0.11 sys = 10.73 CPU) @ 66172.13/s (n=710027)
tp(cached): 12 wallclock secs (11.24 usr +  0.11 sys = 11.35 CPU) @ 132623.79/s (n=1505280)
        ts: 12 wallclock secs (10.52 usr +  0.17 sys = 10.69 CPU) @ 2285.22/s (n=24429)
ts(cached): 11 wallclock secs (10.07 usr +  0.08 sys = 10.15 CPU) @ 144450.74/s (n=1466175)
                Rate     ts     dt dt(cached)    tp tp(cached) ts(cached)   pt    tm
ts            2285/s     --    -8%       -38%  -97%       -98%       -98% -99% -100%
dt            2483/s     9%     --       -32%  -96%       -98%       -98% -99% -100%
dt(cached)    3660/s    60%    47%         --  -94%       -97%       -97% -98% -100%
tp           66172/s  2796%  2565%      1708%    --       -50%       -54% -67%  -96%
tp(cached)  132624/s  5704%  5242%      3523%  100%         --        -8% -35%  -92%
ts(cached)  144451/s  6221%  5718%      3847%  118%         9%         -- -29%  -91%
pt          202599/s  8766%  8060%      5435%  206%        53%        40%   --  -88%
tm         1624694/s 70996% 65339%     44288% 2355%      1125%      1025% 702%    --
    # Subtest: Asia/Tokyo(+0900)
    ok 1
    ok 2
    ok 3
    ok 4
    1..4
ok 3 - Asia/Tokyo(+0900)
Benchmark: running dt, dt(cached), pt, tm, tp, tp(cached), ts, ts(cached) for at least 10 CPU seconds...
        dt: 12 wallclock secs (11.11 usr +  0.08 sys = 11.19 CPU) @ 2103.04/s (n=23533)
dt(cached): 11 wallclock secs (10.30 usr +  0.07 sys = 10.37 CPU) @ 3349.37/s (n=34733)
        pt: 11 wallclock secs (10.66 usr +  0.06 sys = 10.72 CPU) @ 108013.71/s (n=1157907)
        tm: 11 wallclock secs ( 9.96 usr +  0.04 sys = 10.00 CPU) @ 1766303.00/s (n=17663030)
        tp: 10 wallclock secs ( 9.96 usr +  0.08 sys = 10.04 CPU) @ 51387.25/s (n=515928)
tp(cached): 11 wallclock secs (10.26 usr +  0.07 sys = 10.33 CPU) @ 68734.46/s (n=710027)
        ts: 11 wallclock secs (10.46 usr +  0.08 sys = 10.54 CPU) @ 3241.84/s (n=34169)
ts(cached): 11 wallclock secs (10.56 usr +  0.08 sys = 10.64 CPU) @ 107311.65/s (n=1141796)
                Rate     dt     ts dt(cached)    tp tp(cached) ts(cached)    pt    tm
dt            2103/s     --   -35%       -37%  -96%       -97%       -98%  -98% -100%
ts            3242/s    54%     --        -3%  -94%       -95%       -97%  -97% -100%
dt(cached)    3349/s    59%     3%         --  -93%       -95%       -97%  -97% -100%
tp           51387/s  2343%  1485%      1434%    --       -25%       -52%  -52%  -97%
tp(cached)   68734/s  3168%  2020%      1952%   34%         --       -36%  -36%  -96%
ts(cached)  107312/s  5003%  3210%      3104%  109%        56%         --   -1%  -94%
pt          108014/s  5036%  3232%      3125%  110%        57%         1%    --  -94%
tm         1766303/s 83888% 54385%     52635% 3337%      2470%      1546% 1535%    --
    # Subtest: America/Whitehorse(-0700)
    ok 1
    ok 2
    ok 3
    not ok 4
    #   Failed test at author/benchmark.pl line 43.
    #     Structures begin differing at:
    #          $got->[0] = '1388568225'
    #     $expected->[0] = '1388564625'
    1..4
    # Looks like you failed 1 test of 4.
not ok 4 - America/Whitehorse(-0700)
#   Failed test 'America/Whitehorse(-0700)'
#   at author/benchmark.pl line 44.
Benchmark: running dt, dt(cached), pt, tm, tp, tp(cached), ts, ts(cached) for at least 10 CPU seconds...
        dt: 15 wallclock secs (12.77 usr +  0.17 sys = 12.94 CPU) @ 1754.25/s (n=22700)
dt(cached): 10 wallclock secs (10.00 usr +  0.06 sys = 10.06 CPU) @ 3519.98/s (n=35411)
        pt: 10 wallclock secs (10.04 usr +  0.05 sys = 10.09 CPU) @ 105403.96/s (n=1063526)
        tm: 10 wallclock secs (10.64 usr +  0.06 sys = 10.70 CPU) @ 1703065.51/s (n=18222801)
        tp: 11 wallclock secs (10.32 usr +  0.06 sys = 10.38 CPU) @ 48991.43/s (n=508531)
tp(cached): 11 wallclock secs (10.51 usr +  0.05 sys = 10.56 CPU) @ 67027.27/s (n=707808)
        ts: 11 wallclock secs (10.08 usr +  0.05 sys = 10.13 CPU) @ 3237.91/s (n=32800)
ts(cached): 12 wallclock secs (10.71 usr +  0.05 sys = 10.76 CPU) @ 89676.49/s (n=964919)
                Rate     dt     ts dt(cached)    tp tp(cached) ts(cached)    pt    tm
dt            1754/s     --   -46%       -50%  -96%       -97%       -98%  -98% -100%
ts            3238/s    85%     --        -8%  -93%       -95%       -96%  -97% -100%
dt(cached)    3520/s   101%     9%         --  -93%       -95%       -96%  -97% -100%
tp           48991/s  2693%  1413%      1292%    --       -27%       -45%  -54%  -97%
tp(cached)   67027/s  3721%  1970%      1804%   37%         --       -25%  -36%  -96%
ts(cached)   89676/s  5012%  2670%      2448%   83%        34%         --  -15%  -95%
pt          105404/s  5908%  3155%      2894%  115%        57%        18%    --  -94%
tm         1703066/s 96982% 52498%     48283% 3376%      2441%      1799% 1516%    --
1..4
# Looks like you failed 1 test of 4.
```