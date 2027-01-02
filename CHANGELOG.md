# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2027-01-02)

<section class="features">

### Features

-   [`5d5b540`](https://github.com/stdlib-js/stdlib/commit/5d5b540bdcaed2e30ccf7e4acb363a8f2e3e6b47) - add float16 dtype support to `ndarray/slice` [(#15279)](https://github.com/stdlib-js/stdlib/pull/15279)
-   [`9acc079`](https://github.com/stdlib-js/stdlib/commit/9acc07999ecc626e7139cd064b92c4f126349d63) - add float16 dtype support to `ndarray/base/broadcast-scalar` [(#15335)](https://github.com/stdlib-js/stdlib/pull/15335)
-   [`115c788`](https://github.com/stdlib-js/stdlib/commit/115c788f83944eaeb0485f73f16113fcb31b4496) - add float16 dtype support to `ndarray/base/data-buffer` [(#15336)](https://github.com/stdlib-js/stdlib/pull/15336)
-   [`17ec4f6`](https://github.com/stdlib-js/stdlib/commit/17ec4f6d54038c780e4ea2d26d9c0034e176657c) - add float16 dtype support to `ndarray/from-scalar` [(#15243)](https://github.com/stdlib-js/stdlib/pull/15243)
-   [`8213776`](https://github.com/stdlib-js/stdlib/commit/82137761bb1b5eaa4b099f717685fc0234574fe7) - add float16 dtype support to `ndarray/base/ctor` [(#15356)](https://github.com/stdlib-js/stdlib/pull/15356)
-   [`24f9458`](https://github.com/stdlib-js/stdlib/commit/24f945878e0069f0ebdec7d2fbb89eab074bf06c) - add `float16` dtype support [(#18049)](https://github.com/stdlib-js/stdlib/pull/18049)
-   [`9c9b170`](https://github.com/stdlib-js/stdlib/commit/9c9b1705cb6c6a445c2a013d652999dab5aaedbc) - update `ndarray` TypeScript declarations [(#16652)](https://github.com/stdlib-js/stdlib/pull/16652)
-   [`65ec04e`](https://github.com/stdlib-js/stdlib/commit/65ec04e4966521d0c1e6027dba83b15c46a683c3) - add `tensor3d` to namespace
-   [`b97b41a`](https://github.com/stdlib-js/stdlib/commit/b97b41a0b9f08772d2f363b6eb8b602874da1ebe) - add `ndarray/tensor3d` namespace
-   [`a689981`](https://github.com/stdlib-js/stdlib/commit/a689981649c29481176007abf6ce818dff53a10d) - add `ndarray/tensor3d/ctor` [(#14960)](https://github.com/stdlib-js/stdlib/pull/14960)
-   [`ce981c2`](https://github.com/stdlib-js/stdlib/commit/ce981c228d1aa2c2da9106b4bce116433e817eac) - update `ndarray/tensor0d` TypeScript declarations [(#16634)](https://github.com/stdlib-js/stdlib/pull/16634)
-   [`8532612`](https://github.com/stdlib-js/stdlib/commit/8532612665e25b12626b5b4fee18aa396ba95502) - update `ndarray` TypeScript declarations [(#16633)](https://github.com/stdlib-js/stdlib/pull/16633)
-   [`d722907`](https://github.com/stdlib-js/stdlib/commit/d72290787e2a51cf49a7d43291511ab9a29cad45) - add `tensor0d` to namespace
-   [`a3ad26b`](https://github.com/stdlib-js/stdlib/commit/a3ad26b5be1c7c0d0216e69965ce2771e0f971c0) - add `ndarray/tensor0d` namespace
-   [`d5bf322`](https://github.com/stdlib-js/stdlib/commit/d5bf3221f8e6f11678eee433e472e09865b5b69a) - add `ndarray/tensor0d/complex64`
-   [`5ba84ab`](https://github.com/stdlib-js/stdlib/commit/5ba84ab16f4569c2b04b4b78c226f117095b04e8) - add `ndarray/tensor0d/complex128`
-   [`18f8b36`](https://github.com/stdlib-js/stdlib/commit/18f8b361aea512caf30db01aceb7ad5a064e7826) - add `ndarray/tensor0d/complex-ctor-factory`
-   [`8fdfc05`](https://github.com/stdlib-js/stdlib/commit/8fdfc055836accd006230bc256e10050cac1a791) - add `ndarray/tensor0d/generic`
-   [`65ff481`](https://github.com/stdlib-js/stdlib/commit/65ff481a01f761a7b48f0c3cc8520e6969923832) - add `ndarray/tensor0d/bool`
-   [`9802722`](https://github.com/stdlib-js/stdlib/commit/9802722baf05354cc3b66de292154536d80e0a93) - add `ndarray/tensor0d/uint8c`
-   [`b081db7`](https://github.com/stdlib-js/stdlib/commit/b081db7f6dbf53a2e5bf34da305e5881e0db8bdb) - add `ndarray/tensor0d/uint8`
-   [`00a9659`](https://github.com/stdlib-js/stdlib/commit/00a96597dc2873ca436de2cd8980defa42f75eb3) - add `ndarray/tensor0d/int8`
-   [`237afe4`](https://github.com/stdlib-js/stdlib/commit/237afe446eb242edbb14db96d40c5989ac11253f) - add `ndarray/tensor0d/uint16`
-   [`96c32d8`](https://github.com/stdlib-js/stdlib/commit/96c32d8950936f81982432d03c5d086c57e8129b) - add `ndarray/tensor0d/int16`
-   [`91cf90c`](https://github.com/stdlib-js/stdlib/commit/91cf90c2eeb9a00f43eedc715764775993efebfd) - add `ndarray/tensor0d/uint32`
-   [`03f4b2a`](https://github.com/stdlib-js/stdlib/commit/03f4b2a0740bf11da329b5239352e8f7a1090d1d) - add `ndarray/tensor0d/int32`
-   [`41baa32`](https://github.com/stdlib-js/stdlib/commit/41baa3254676a8ff1b3f7e407a1e7593cefe131c) - add `ndarray/tensor0d/float32`
-   [`1621270`](https://github.com/stdlib-js/stdlib/commit/162127080cd86985ce4a9a60187ccf16d6084ca2) - add `ndarray/tensor0d/float64`
-   [`5687475`](https://github.com/stdlib-js/stdlib/commit/5687475d0d8d3e28445bbd0d94a3cdde85994f33) - add `ndarray/tensor0d/ctor-factory`
-   [`40613b0`](https://github.com/stdlib-js/stdlib/commit/40613b0942edea1eba56f4b64b48b484b3aa03cd) - add `ndarray/tensor0d/ctor`
-   [`d2cc6ff`](https://github.com/stdlib-js/stdlib/commit/d2cc6ff125bf0bc7a48439e12aa624eac2bbbdaf) - update `ndarray/matrix` TypeScript declarations [(#16516)](https://github.com/stdlib-js/stdlib/pull/16516)
-   [`19527da`](https://github.com/stdlib-js/stdlib/commit/19527da88483518e607e4d1d28999af141830090) - add `GenericMatrix` to namespace
-   [`7680dcc`](https://github.com/stdlib-js/stdlib/commit/7680dcc7ef06b3253ad49b8fc96a46dfd4457d2b) - add `ndarray/matrix/generic`
-   [`5ac82c2`](https://github.com/stdlib-js/stdlib/commit/5ac82c211f327c00e3872364bdb1dcad1d64f387) - update `ndarray/base` TypeScript declarations [(#16481)](https://github.com/stdlib-js/stdlib/pull/16481)
-   [`dc28a63`](https://github.com/stdlib-js/stdlib/commit/dc28a63a1295e33f138bafa3cf41f30168ddd198) - update `ndarray/vector` TypeScript declarations [(#16484)](https://github.com/stdlib-js/stdlib/pull/16484)
-   [`306998e`](https://github.com/stdlib-js/stdlib/commit/306998e8acf2c85c48b8277771f35bac438fc8b8) - add `GenericVector` to namespace
-   [`d7bef11`](https://github.com/stdlib-js/stdlib/commit/d7bef113249f11e582a5282f9ce2402129391229) - add `ndarray/vector/generic`
-   [`5178645`](https://github.com/stdlib-js/stdlib/commit/51786453bb62ce9732ee935cd5a9e9b16c267415) - add `ndarraylikes2objects` to namespace
-   [`b2c3ac9`](https://github.com/stdlib-js/stdlib/commit/b2c3ac9152d0ba245aa07a9655c942ea3f1883ab) - add `ndarray/base/ndarraylikes2objects`
-   [`a5dc07d`](https://github.com/stdlib-js/stdlib/commit/a5dc07d4ab8be29e661050e3fc389936a8748423) - update `ndarray` TypeScript declarations [(#16415)](https://github.com/stdlib-js/stdlib/pull/16415)
-   [`b14ef36`](https://github.com/stdlib-js/stdlib/commit/b14ef366ffe43bc1ff1fe26fffc842ce6d8d4448) - update `ndarray/matrix` TypeScript declarations [(#16414)](https://github.com/stdlib-js/stdlib/pull/16414)
-   [`d0b1fab`](https://github.com/stdlib-js/stdlib/commit/d0b1fabb02e286febe24892faa5c96b978ff3637) - add `arraybuffer2ndarray` to namespace
-   [`2f24c6d`](https://github.com/stdlib-js/stdlib/commit/2f24c6d5da9b65e862d9def45bc8a0cd2e2df9de) - add `ndarray/from-arraybuffer`
-   [`c4bb8b8`](https://github.com/stdlib-js/stdlib/commit/c4bb8b8621ad88b594bc7e458c7ba89f6332689e) - add `BooleanMatrix` to namespace
-   [`d395cea`](https://github.com/stdlib-js/stdlib/commit/d395cea8dd7f16102f633debea6c12cee9fa4d15) - add `ndarray/matrix/bool`
-   [`1f53e6b`](https://github.com/stdlib-js/stdlib/commit/1f53e6b37e3190c6731a08bfafb4ad13b177ae2d) - add `Uint8ClampedMatrix` to namespace
-   [`22a7b03`](https://github.com/stdlib-js/stdlib/commit/22a7b030c2609878957dd3faf6b0ea82047177dd) - add `ndarray/matrix/uint8c`
-   [`9c73d47`](https://github.com/stdlib-js/stdlib/commit/9c73d474fd2c2db3dd6ed7e878d6fb7f9bc37bbb) - add `Uint8Matrix` to namespace
-   [`2796522`](https://github.com/stdlib-js/stdlib/commit/2796522c0e92010eca67fc5777b338f053cc6949) - add `ndarray/matrix/uint8`
-   [`076901c`](https://github.com/stdlib-js/stdlib/commit/076901c672593ebd8c51ea92d80257164ff473e7) - add `Int8Matrix` to namespace
-   [`3d3964d`](https://github.com/stdlib-js/stdlib/commit/3d3964d2989150c60a947c8e79fb1303b47ca57a) - add `ndarray/matrix/int8`
-   [`3feb10e`](https://github.com/stdlib-js/stdlib/commit/3feb10e049fe73e8266d330bd3db05f347386b16) - update `ndarray/matrix` TypeScript declarations [(#16392)](https://github.com/stdlib-js/stdlib/pull/16392)
-   [`925ccb5`](https://github.com/stdlib-js/stdlib/commit/925ccb5f7f70f2de33d753bca8195bf6eda56acb) - add `Uint16Matrix` to namespace
-   [`620f4d8`](https://github.com/stdlib-js/stdlib/commit/620f4d87c96842943e7583bfe6928228fb0a9a79) - add `ndarray/matrix/uint16`
-   [`64e7d22`](https://github.com/stdlib-js/stdlib/commit/64e7d22e736e929315a849ba947b478577640ab2) - add `Uint32Matrix` to namespace
-   [`22c2a39`](https://github.com/stdlib-js/stdlib/commit/22c2a397c181117aef125afc4428930bbed69f89) - add `ndarray/matrix/uint32`
-   [`5ec3677`](https://github.com/stdlib-js/stdlib/commit/5ec3677ec638bc4b1540b2e63383db29b9176fa0) - add `Int16Matrix` to namespace
-   [`55f408c`](https://github.com/stdlib-js/stdlib/commit/55f408c209620b8388bfce4cc589a6014bc9377d) - add `ndarray/matrix/int16`
-   [`2f63119`](https://github.com/stdlib-js/stdlib/commit/2f6311946a3be5d683c91f74553f3c473f8f77fb) - add float16 dtype support to `ndarray/find` [(#15867)](https://github.com/stdlib-js/stdlib/pull/15867)
-   [`ca323e3`](https://github.com/stdlib-js/stdlib/commit/ca323e326feb01b5c07999206dab493c66f925ef) - add float16 dtype support to `ndarray/to-locale-string` [(#15869)](https://github.com/stdlib-js/stdlib/pull/15869)
-   [`03dc637`](https://github.com/stdlib-js/stdlib/commit/03dc637c88649be394fe826eda0ca395f5698ff3) - add float16 dtype support to `ndarray/to-string` [(#15870)](https://github.com/stdlib-js/stdlib/pull/15870)
-   [`40e6a9e`](https://github.com/stdlib-js/stdlib/commit/40e6a9e4cc2d941aa2c62c6365c1351ff139850e) - add float16 dtype support to `ndarray/from-scalar-like` [(#15244)](https://github.com/stdlib-js/stdlib/pull/15244)
-   [`81645db`](https://github.com/stdlib-js/stdlib/commit/81645db64e0d7a9d27a59850ae50001534edb809) - update `ndarray/base` TypeScript declarations [(#15838)](https://github.com/stdlib-js/stdlib/pull/15838)
-   [`85f3d87`](https://github.com/stdlib-js/stdlib/commit/85f3d878b126107b24ba09fd08bea53307422087) - add float16 dtype support to `ndarray/base/empty-like` [(#15739)](https://github.com/stdlib-js/stdlib/pull/15739)
-   [`ce01d62`](https://github.com/stdlib-js/stdlib/commit/ce01d62f42a0f04f16f413f93dea56794a601211) - add float16 dtype support to `ndarray/base/from-array` [(#15742)](https://github.com/stdlib-js/stdlib/pull/15742)
-   [`745b7b2`](https://github.com/stdlib-js/stdlib/commit/745b7b23ad7c544eeaa33344aae3e79ba3404062) - add float16 dtype support to `ndarray/base/from-scalar` [(#15743)](https://github.com/stdlib-js/stdlib/pull/15743)
-   [`2e4d8af`](https://github.com/stdlib-js/stdlib/commit/2e4d8af6edb78e37812c0f124cb0fda43cee720f) - add float16 dtype support to `ndarray/slice-from` [(#15744)](https://github.com/stdlib-js/stdlib/pull/15744)
-   [`682a1f9`](https://github.com/stdlib-js/stdlib/commit/682a1f9c78b6af207258e6211089f76ceb3e8e44) - add float16 dtype support to `ndarray/slice-to` [(#15747)](https://github.com/stdlib-js/stdlib/pull/15747)
-   [`126c9e0`](https://github.com/stdlib-js/stdlib/commit/126c9e007c306e49041977eab2bb6c14d1ad3500) - add float16 dtype support to `ndarray/slice-dimension-to` [(#15749)](https://github.com/stdlib-js/stdlib/pull/15749)
-   [`3388e07`](https://github.com/stdlib-js/stdlib/commit/3388e077358cc0b59470c80634283489e004affa) - add float16 dtype support to `ndarray/slice-dimension-from` [(#15748)](https://github.com/stdlib-js/stdlib/pull/15748)
-   [`e152ec2`](https://github.com/stdlib-js/stdlib/commit/e152ec2a7c7aa789bf3eaf483398768457930b62) - add `ndarray/base/kernels/generic/ternary-strided1d/unblocked` [(#15630)](https://github.com/stdlib-js/stdlib/pull/15630)
-   [`25aa58a`](https://github.com/stdlib-js/stdlib/commit/25aa58ae7756fbb2460bb9f423fa9467b3f9acf2) - add `ndarray/base/kernels/generic/ternary-strided1d/blocked` [(#15558)](https://github.com/stdlib-js/stdlib/pull/15558)
-   [`02791af`](https://github.com/stdlib-js/stdlib/commit/02791af708223481dfa7739251892a6e5644977b) - add float16 dtype support to `ndarray/base/slice-to` [(#15531)](https://github.com/stdlib-js/stdlib/pull/15531)
-   [`736ac5e`](https://github.com/stdlib-js/stdlib/commit/736ac5eb4396e350e060df6008acaffb1b8c994a) - add float16 dtype support to `ndarray/base/slice-dimension-to` [(#15530)](https://github.com/stdlib-js/stdlib/pull/15530)
-   [`dd7e84b`](https://github.com/stdlib-js/stdlib/commit/dd7e84bf3221965bfc4a985abaed16d01a25b67b) - add float16 dtype support to `ndarray/base/slice-dimension-from` [(#15529)](https://github.com/stdlib-js/stdlib/pull/15529)
-   [`4d16cdd`](https://github.com/stdlib-js/stdlib/commit/4d16cdd8dbff71baa354d084f6b7a41713531141) - add float16 dtype support to `ndarray/base/slice-dimension` [(#15527)](https://github.com/stdlib-js/stdlib/pull/15527)
-   [`af5669c`](https://github.com/stdlib-js/stdlib/commit/af5669ca33f3f6e54f761853d1ed040d24f7012c) - add float16 dtype support to `ndarray/base/slice-assign` [(#15525)](https://github.com/stdlib-js/stdlib/pull/15525)
-   [`e08bfd5`](https://github.com/stdlib-js/stdlib/commit/e08bfd50feecb0c5eef906ed97405b5b47cbce03) - add float16 dtype support to `ndarray/base/slice-from` [(#15524)](https://github.com/stdlib-js/stdlib/pull/15524)
-   [`c97de20`](https://github.com/stdlib-js/stdlib/commit/c97de2026feb870549fec4a547af9889583b9e99) - add float16 dtype support to `ndarray/base/slice` [(#15522)](https://github.com/stdlib-js/stdlib/pull/15522)
-   [`048df54`](https://github.com/stdlib-js/stdlib/commit/048df548cefa6a5c9e2330cf542e9b8169b73ffc) - add float16 dtype support to `ndarray/base/zeros-like` [(#15495)](https://github.com/stdlib-js/stdlib/pull/15495)
-   [`9d3c25e`](https://github.com/stdlib-js/stdlib/commit/9d3c25e472f5a38d2cb39182b3ccd306802a0276) - add float16 dtype support to `ndarray/base/transpose` [(#15496)](https://github.com/stdlib-js/stdlib/pull/15496)
-   [`13dd490`](https://github.com/stdlib-js/stdlib/commit/13dd4907d9a897cffce419ff738b46f74708d19b) - add float16 dtype support to `ndarray/base/ones-like` [(#15494)](https://github.com/stdlib-js/stdlib/pull/15494)
-   [`123c0ed`](https://github.com/stdlib-js/stdlib/commit/123c0edfad02840cbe876c40338841990f426836) - add float16 dtype support to `ndarray/base/nans-like` [(#15449)](https://github.com/stdlib-js/stdlib/pull/15449)
-   [`91244cd`](https://github.com/stdlib-js/stdlib/commit/91244cd87e3d571a51ffd1de7a793ebcbec83147) - add float16 dtype support to `ndarray/base/full` [(#15429)](https://github.com/stdlib-js/stdlib/pull/15429)
-   [`2283ae0`](https://github.com/stdlib-js/stdlib/commit/2283ae09157f485a937f0aa62b91f3a56a112b9b) - add float16 dtype support to `ndarray/base/ones` [(#15432)](https://github.com/stdlib-js/stdlib/pull/15432)
-   [`19ba44c`](https://github.com/stdlib-js/stdlib/commit/19ba44c6719287a70a9127663ed554d1493c737b) - add float16 dtype support to `ndarray/base/full-by` [(#15433)](https://github.com/stdlib-js/stdlib/pull/15433)
-   [`2e195f2`](https://github.com/stdlib-js/stdlib/commit/2e195f2882e753e2f467ff5b0049467c70151062) - add float16 dtype support to `ndarray/base/nans` [(#15434)](https://github.com/stdlib-js/stdlib/pull/15434)
-   [`5f6b7b3`](https://github.com/stdlib-js/stdlib/commit/5f6b7b35889c91d3183477fce13c5e15c6320d92) - add `ndarray/base/kernels/generic/binary-strided1d/blocked` [(#14939)](https://github.com/stdlib-js/stdlib/pull/14939)
-   [`46f04eb`](https://github.com/stdlib-js/stdlib/commit/46f04ebe040918f014194ef90470f39c866ce712) - add float16 dtype support to `ndarray/ones` [(#15276)](https://github.com/stdlib-js/stdlib/pull/15276)
-   [`920106e`](https://github.com/stdlib-js/stdlib/commit/920106e17dd93027fac9d9648bc0303c8aabfbb8) - add support for `float16` data type [(#15340)](https://github.com/stdlib-js/stdlib/pull/15340)
-   [`51a1812`](https://github.com/stdlib-js/stdlib/commit/51a1812de06d6c40a104be53b92515c8e6fb9809) - add float16 dtype support to `ndarray/ones-like` [(#15277)](https://github.com/stdlib-js/stdlib/pull/15277)
-   [`f6e94bd`](https://github.com/stdlib-js/stdlib/commit/f6e94bdde9601a2e893feb6c30f6c07a0d97a220) - add float16 dtype support to `ndarray/reject` [(#15278)](https://github.com/stdlib-js/stdlib/pull/15278)
-   [`ae93ffd`](https://github.com/stdlib-js/stdlib/commit/ae93ffdb56d57bce3ebbe8564269cff5a461ef03) - add float16 dtype support to `ndarray/zeros-like` [(#15280)](https://github.com/stdlib-js/stdlib/pull/15280)
-   [`c278d13`](https://github.com/stdlib-js/stdlib/commit/c278d135f0b97e37321d9c7ff4e65421029670e5) - add float16 dtype support to `ndarray/base/empty` [(#15282)](https://github.com/stdlib-js/stdlib/pull/15282)
-   [`13c6723`](https://github.com/stdlib-js/stdlib/commit/13c6723b3f9f5cb9aa3169eadaeb88e03be5e23c) - add float16 dtype support to `ndarray/min-dtype` [(#15290)](https://github.com/stdlib-js/stdlib/pull/15290)
-   [`abd365a`](https://github.com/stdlib-js/stdlib/commit/abd365a80596e407afc42fe806b2c113857423d4) - add float16 dtype support to `ndarray/filter-map` [(#15234)](https://github.com/stdlib-js/stdlib/pull/15234)
-   [`551a13c`](https://github.com/stdlib-js/stdlib/commit/551a13c30bc3e5d0079e2163a759a037481b58ff) - add float16 dtype support to `ndarray/for-each` [(#15236)](https://github.com/stdlib-js/stdlib/pull/15236)
-   [`4ba080a`](https://github.com/stdlib-js/stdlib/commit/4ba080a0f00815a1e00c81a0a063724b4cedc268) - add float16 dtype support to `ndarray/nans-like` [(#15252)](https://github.com/stdlib-js/stdlib/pull/15252)
-   [`83e2790`](https://github.com/stdlib-js/stdlib/commit/83e2790a1e95b65d969b50cbe9da03a7623d98cf) - add float16 dtype support to `ndarray/nans` [(#15251)](https://github.com/stdlib-js/stdlib/pull/15251)
-   [`a2aaa2b`](https://github.com/stdlib-js/stdlib/commit/a2aaa2b22422a3b5db27fb5ce0b50ba5c0023fe1) - add float16 dtype support to `ndarray/map` [(#15250)](https://github.com/stdlib-js/stdlib/pull/15250)
-   [`24f7b25`](https://github.com/stdlib-js/stdlib/commit/24f7b25084a90d7d02896ae1086b90b6869a9b15) - add float16 dtype support to `ndarray/filter` [(#15232)](https://github.com/stdlib-js/stdlib/pull/15232)
-   [`b116ddc`](https://github.com/stdlib-js/stdlib/commit/b116ddc030b397cc478e69e37cec904d41db4fdf) - add float16 dtype support to `ndarray/empty` [(#15181)](https://github.com/stdlib-js/stdlib/pull/15181)
-   [`024e902`](https://github.com/stdlib-js/stdlib/commit/024e9026cf58fa31b126ae55a345bd5617d915ec) - add float16 dtype support to `ndarray/empty-like` [(#15231)](https://github.com/stdlib-js/stdlib/pull/15231)
-   [`e28d7ee`](https://github.com/stdlib-js/stdlib/commit/e28d7ee417cd3699f300aa98a85cecce04f7d0ef) - add float16 dtype support to `ndarray/base/zeros` [(#15225)](https://github.com/stdlib-js/stdlib/pull/15225)
-   [`3c55bd8`](https://github.com/stdlib-js/stdlib/commit/3c55bd8f2b9fb04d340260ab7feab7eb7cdf4417) - add float16 dtype support to `ndarray/data-buffer` [(#15164)](https://github.com/stdlib-js/stdlib/pull/15164)
-   [`9b2637c`](https://github.com/stdlib-js/stdlib/commit/9b2637cb621d008ed179885ca15168b94cfecb1c) - add float16 dtype support to `ndarray/zeros` [(#15158)](https://github.com/stdlib-js/stdlib/pull/15158)
-   [`e64166c`](https://github.com/stdlib-js/stdlib/commit/e64166c9bb7f3d6096dfef4b5f3f7c62c120fd88) - add float16 dtype support to `ndarray/broadcast-scalar-like` [(#15111)](https://github.com/stdlib-js/stdlib/pull/15111)
-   [`1529efe`](https://github.com/stdlib-js/stdlib/commit/1529efe2e5217bfa815e0a89b8d836b36a410c7a) - update `ndarray` TypeScript declarations [(#14993)](https://github.com/stdlib-js/stdlib/pull/14993)
-   [`7653b18`](https://github.com/stdlib-js/stdlib/commit/7653b18ee4d74e86124032cdf000203d1e558a86) - add `matrix` to namespace
-   [`b126777`](https://github.com/stdlib-js/stdlib/commit/b126777091a2719d9e696dee87e45bf2969e6160) - add `ndarray/base/kernels/generic/binary-strided1d/unblocked` [(#14666)](https://github.com/stdlib-js/stdlib/pull/14666)
-   [`5c85690`](https://github.com/stdlib-js/stdlib/commit/5c85690727b15b52407f568d850f03356879dc23) - export individual kernels
-   [`f9d7e87`](https://github.com/stdlib-js/stdlib/commit/f9d7e877336831440a5f7730b75825535f55e637) - export individual kernels
-   [`d9249d2`](https://github.com/stdlib-js/stdlib/commit/d9249d20cfec52a4742a02008c4c84d8b92d612a) - add `ndarray/base/clip-upper-index` [(#14556)](https://github.com/stdlib-js/stdlib/pull/14556)
-   [`cb7c674`](https://github.com/stdlib-js/stdlib/commit/cb7c674be0615fb38e4ddcdec80c52581b224e25) - update `ndarray/base` TypeScript declarations [(#14464)](https://github.com/stdlib-js/stdlib/pull/14464)
-   [`5500b7c`](https://github.com/stdlib-js/stdlib/commit/5500b7c8f280c02568ed9bfac2f01ae22324b82f) - add `clipIndex` to namespace
-   [`d681a2e`](https://github.com/stdlib-js/stdlib/commit/d681a2e7667990b06abb08a1aaf2ab205be20846) - add `ndarray/base/clip-index` [(#14432)](https://github.com/stdlib-js/stdlib/pull/14432)
-   [`303b85c`](https://github.com/stdlib-js/stdlib/commit/303b85cb9b358b43a2f69e537f5dbaeebdad89a7) - update `ndarray/base` TypeScript declarations [(#14366)](https://github.com/stdlib-js/stdlib/pull/14366)
-   [`2359f61`](https://github.com/stdlib-js/stdlib/commit/2359f618e3d65ff3c006f90e58f44b397c96b3e1) - add `ndarray/base/kernels/generic/unary-strided1d/unblocked`
-   [`fb041a6`](https://github.com/stdlib-js/stdlib/commit/fb041a68a9bcc18b7078e26ea11118d5459c2b3c) - add `ndarray/base/kernels/generic/unary-strided1d/strategy`
-   [`0f459b6`](https://github.com/stdlib-js/stdlib/commit/0f459b6e5188aee3701259e63d793bef371ab41c) - add `ndarray/base/kernels/generic/unary-strided1d/blocked`
-   [`0a69d61`](https://github.com/stdlib-js/stdlib/commit/0a69d61b9e81475ea3d73179b78b35859a29a148) - add `ndarray/base/kernels/utils/increment-offsets`
-   [`c80658c`](https://github.com/stdlib-js/stdlib/commit/c80658c5375d12779a4ea876d58db0a11abf01da) - add `setDescriptorOffsets` to namespace
-   [`e420c9c`](https://github.com/stdlib-js/stdlib/commit/e420c9c71f8d4822a89f16c585b7d00a25d40d13) - add `ndarray/base/set-descriptor-offsets`
-   [`9890d24`](https://github.com/stdlib-js/stdlib/commit/9890d24b3b2c313681dd48f721d67e8f820103db) - add `offsets` to namespace
-   [`4bcb096`](https://github.com/stdlib-js/stdlib/commit/4bcb096c8138f5a9b8b53fcfec710f96809886fc) - add `ndarray/base/offsets`
-   [`4b16c6e`](https://github.com/stdlib-js/stdlib/commit/4b16c6ed254600362147eb47602af2687ac97814) - update `ndarray/matrix` TypeScript declarations [(#13160)](https://github.com/stdlib-js/stdlib/pull/13160)
-   [`2e56dfa`](https://github.com/stdlib-js/stdlib/commit/2e56dfa5c8f48ea64c01692be8cc4ef5a7999d1e) - add `Int32Matrix` to namespace
-   [`03d3cb0`](https://github.com/stdlib-js/stdlib/commit/03d3cb0a816d66f3f6030b2264f839936877ab57) - add `ndarray/matrix/int32`
-   [`f5beb7b`](https://github.com/stdlib-js/stdlib/commit/f5beb7b7fcecce5c85c4f731e4df9eceb7c98578) - add `Complex64Matrix` to namespace
-   [`117fe75`](https://github.com/stdlib-js/stdlib/commit/117fe751816caf42111d31fa39b9fe2503ad6665) - add `ndarray/matrix/complex64`
-   [`938cdf3`](https://github.com/stdlib-js/stdlib/commit/938cdf3e67b39a60c4dbac0b59f4100489abbe74) - add `Complex128Matrix` to namespace
-   [`6e71938`](https://github.com/stdlib-js/stdlib/commit/6e719388f340e1b01f4831cc2d64d1d662ad32df) - add `ndarray/matrix/complex128`
-   [`f4b524c`](https://github.com/stdlib-js/stdlib/commit/f4b524c3b7329c10f3623aa534bbc36434342620) - add `Float32Matrix` to namespace
-   [`d93e3df`](https://github.com/stdlib-js/stdlib/commit/d93e3df2ee39745a4af0f9c7341c77446b43f220) - add `ndarray/matrix/float32`
-   [`31016c4`](https://github.com/stdlib-js/stdlib/commit/31016c40769d96ea8d60dc03967378373f12b997) - add `Float64Matrix` to namespace
-   [`af1484d`](https://github.com/stdlib-js/stdlib/commit/af1484d610d52886bd70176a603945b734480f7d) - add `ndarray/matrix/float64`
-   [`9e91810`](https://github.com/stdlib-js/stdlib/commit/9e91810bfa37f32b66e04ac1ee69b640ea2e43ff) - update `ndarray/base/assert` TypeScript declarations [(#13119)](https://github.com/stdlib-js/stdlib/pull/13119)
-   [`8bf9161`](https://github.com/stdlib-js/stdlib/commit/8bf91614301abf9249ff3ea9379baa4bc6c450e0) - add `ndarray/matrix` namespace
-   [`dc9a2a7`](https://github.com/stdlib-js/stdlib/commit/dc9a2a7eb4962f9743ba7a7369a6593669370296) - add `ndarray/matrix/ctor`
-   [`585603b`](https://github.com/stdlib-js/stdlib/commit/585603b45bb17f82056940bd0cf3dca981a20fbb) - add support for `Float16Array`
-   [`c9a4e5c`](https://github.com/stdlib-js/stdlib/commit/c9a4e5ce4cfa693bb66df02c8182e003a88f9b20) - add `isGenericDataType`
-   [`d4323d4`](https://github.com/stdlib-js/stdlib/commit/d4323d42b1e6509b6fc8fd2cbb44117f1011b1aa) - add `ndarray/base/assert/is-generic-data-type`
-   [`34da35d`](https://github.com/stdlib-js/stdlib/commit/34da35d9674e4dcf02465949fd39eaf4b3a342e3) - add `isBinaryDataType` to namespace
-   [`3b85408`](https://github.com/stdlib-js/stdlib/commit/3b85408231a00d40ac90c05c971ce83576e65ba0) - add `ndarray/base/assert/is-binary-data-type`
-   [`e98a2a0`](https://github.com/stdlib-js/stdlib/commit/e98a2a0ffd29fe7da7a95ac18b4a1e519464fde0) - update `ndarray/base` TypeScript declarations [(#12688)](https://github.com/stdlib-js/stdlib/pull/12688)
-   [`c016f87`](https://github.com/stdlib-js/stdlib/commit/c016f877831218b06cb925732a4f33612b58d5f8) - add `assignDiagonal` to namespace
-   [`b186702`](https://github.com/stdlib-js/stdlib/commit/b186702222b3b2cd2039d886b62ce78bd2f6af3b) - add `ndarray/base/assign-diagonal` [(#11993)](https://github.com/stdlib-js/stdlib/pull/11993)
-   [`e08276d`](https://github.com/stdlib-js/stdlib/commit/e08276d789ba1671769175bf5d2c3c5f587f6dca) - update `ndarray` TypeScript declarations [(#12593)](https://github.com/stdlib-js/stdlib/pull/12593)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`ab70d0e`](https://github.com/stdlib-js/stdlib/commit/ab70d0eaa5ce27255a6a848cc26b5559a8c1029d) - correct argument positions and values in error messages [(#18135)](https://github.com/stdlib-js/stdlib/pull/18135)
-   [`9c2a9b2`](https://github.com/stdlib-js/stdlib/commit/9c2a9b2225154b4b93928d42c6c73fba4e107163) - support empty ndarrays in `ndarray/base/rot90` and `ndarray/base/rotr90` [(#18163)](https://github.com/stdlib-js/stdlib/pull/18163)
-   [`10ac213`](https://github.com/stdlib-js/stdlib/commit/10ac21391d05cc121dbb0d1009650a6f75302f43) - correctly increment index offsets [(#18066)](https://github.com/stdlib-js/stdlib/pull/18066)
-   [`0153054`](https://github.com/stdlib-js/stdlib/commit/0153054dcc623cec0d88e6086e92f99ccbfbd2d9) - use correct loop bounds in 4d kernels [(#17730)](https://github.com/stdlib-js/stdlib/pull/17730)
-   [`e34df36`](https://github.com/stdlib-js/stdlib/commit/e34df36ed3c94c53e1bb5ca195d4e56a4f3e957d) - ensure correct stride delta calculation for column-major 2d arrays [(#17724)](https://github.com/stdlib-js/stdlib/pull/17724)
-   [`9e2243e`](https://github.com/stdlib-js/stdlib/commit/9e2243eff3e0907c53fe7fe18be56e1f31022b79) - handle boolean ndarrays in `ndarray/base/includes` [(#17619)](https://github.com/stdlib-js/stdlib/pull/17619)
-   [`0cb5f65`](https://github.com/stdlib-js/stdlib/commit/0cb5f6598f25a6652972198e0483b1a2626ba3e0) - constrain output dtype against the output element type [(#12630)](https://github.com/stdlib-js/stdlib/pull/12630)
-   [`0319376`](https://github.com/stdlib-js/stdlib/commit/03193764064c422b0ace35f3f089fd49c1aec152) - avoid object mutation [(#16605)](https://github.com/stdlib-js/stdlib/pull/16605)
-   [`2ab87b3`](https://github.com/stdlib-js/stdlib/commit/2ab87b34f5d8e2877f1840846e6912d261ca234b) - ensure correct type signatures and clarify calling conventions
-   [`a008980`](https://github.com/stdlib-js/stdlib/commit/a0089803c3f7275dcb16153e7ef53f0f2ab277c7) - ensure support for zero-dimensional ndarrays
-   [`489e3ab`](https://github.com/stdlib-js/stdlib/commit/489e3ab218cb5c6da7ade17cddd942303ab5585f) - account for \"empty\" 0d ndarrays
-   [`96ed2fa`](https://github.com/stdlib-js/stdlib/commit/96ed2faff14d10a798f3d84d267a26e7a78b0759) - return loop permutation indices from `ndarray/base/*loop-interchange-order` packages [(#15812)](https://github.com/stdlib-js/stdlib/pull/15812)
-   [`c21221c`](https://github.com/stdlib-js/stdlib/commit/c21221c1a4ec8709eaca86aa5acc984e4aafda6d) - add missing option validation [(#14966)](https://github.com/stdlib-js/stdlib/pull/14966)
-   [`668ccdd`](https://github.com/stdlib-js/stdlib/commit/668ccdd7e8a924d21f431ca83782bb8f6af724f2) - add missing arguments to `format` calls [(#14517)](https://github.com/stdlib-js/stdlib/pull/14517)
-   [`6ba7e59`](https://github.com/stdlib-js/stdlib/commit/6ba7e5910d85debbb0dd39ea8cfdaf8c458ffe4d) - address off-by-one bug [(#14352)](https://github.com/stdlib-js/stdlib/pull/14352)
-   [`b2b099d`](https://github.com/stdlib-js/stdlib/commit/b2b099d42101650779830516980e8e6188bf6bfb) - avoid block iteration when needing strict traversal order
-   [`be96f28`](https://github.com/stdlib-js/stdlib/commit/be96f28fa80edb1ea8d516053fbab3d01893bc66) - avoid block iteration when needing strict traversal order
-   [`92b5eb4`](https://github.com/stdlib-js/stdlib/commit/92b5eb479a9ba6d3fe4f722d2f1b47e61a03122c) - use correct argument during error message interpolation and update descriptions [(#13105)](https://github.com/stdlib-js/stdlib/pull/13105)
-   [`e6cc42b`](https://github.com/stdlib-js/stdlib/commit/e6cc42bab0268753252236d0e7511c97443754cc) - correct typo in enum name and fix C examples [(#13088)](https://github.com/stdlib-js/stdlib/pull/13088)
-   [`aedcf13`](https://github.com/stdlib-js/stdlib/commit/aedcf1310cfe8c323ca03bf52d5f27021f5b8927) - wrap `RangeError` messages with `format` [(#12912)](https://github.com/stdlib-js/stdlib/pull/12912)
-   [`098451f`](https://github.com/stdlib-js/stdlib/commit/098451fcfd33729cc05260ae5c74113819741f80) - widen `mode` option type in `ndarray/sub2ind` to accept a single mode [(#12628)](https://github.com/stdlib-js/stdlib/pull/12628)
-   [`b696736`](https://github.com/stdlib-js/stdlib/commit/b696736186a5c6acce24c49f6b613832941c0cf1) - bind generic type parameter to input ndarray in `ndarray/with` [(#12626)](https://github.com/stdlib-js/stdlib/pull/12626)
-   [`a2a20a2`](https://github.com/stdlib-js/stdlib/commit/a2a20a2a6731a73a6e58cdf84d4e527ae939799e) - infer input ndarray type in `ndarray/some-by` assign overloads [(#12627)](https://github.com/stdlib-js/stdlib/pull/12627)
-   [`07a3349`](https://github.com/stdlib-js/stdlib/commit/07a3349f6ab025490bafad9cd3b2d08df70f1fed) - use correct export names [(#12665)](https://github.com/stdlib-js/stdlib/pull/12665)
-   [`4e89875`](https://github.com/stdlib-js/stdlib/commit/4e898755cf98f6e3b8d8c24079fb9ea7730f2d9c) - preserve input ndarray type in `ndarray/base/maybe-broadcast-array-except-dimensions` [(#12629)](https://github.com/stdlib-js/stdlib/pull/12629)
-   [`95016b8`](https://github.com/stdlib-js/stdlib/commit/95016b8c7179f978fb8ef5b272cff36b523e06e6) - add missing import in `ndarray/base/unflatten` declarations [(#12625)](https://github.com/stdlib-js/stdlib/pull/12625)

</section>

<!-- /.bug-fixes -->

<section class="issues">

### Closed Issues

A total of 11 issues were closed in this release:

[#13237](https://github.com/stdlib-js/stdlib/issues/13237), [#13963](https://github.com/stdlib-js/stdlib/issues/13963), [#14574](https://github.com/stdlib-js/stdlib/issues/14574), [#14959](https://github.com/stdlib-js/stdlib/issues/14959), [#14963](https://github.com/stdlib-js/stdlib/issues/14963), [#16308](https://github.com/stdlib-js/stdlib/issues/16308), [#16454](https://github.com/stdlib-js/stdlib/issues/16454), [#16796](https://github.com/stdlib-js/stdlib/issues/16796), [#17616](https://github.com/stdlib-js/stdlib/issues/17616), [#17719](https://github.com/stdlib-js/stdlib/issues/17719), [#17729](https://github.com/stdlib-js/stdlib/issues/17729)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`0123775`](https://github.com/stdlib-js/stdlib/commit/0123775a9ce6aaeff1baba5ae4438ad7395a96f0) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/flatten-by` [(#18131)](https://github.com/stdlib-js/stdlib/pull/18131) _(by Ronit Sawaiyan)_
-   [`ab70d0e`](https://github.com/stdlib-js/stdlib/commit/ab70d0eaa5ce27255a6a848cc26b5559a8c1029d) - **fix:** correct argument positions and values in error messages [(#18135)](https://github.com/stdlib-js/stdlib/pull/18135) _(by Uday Gund)_
-   [`e8f6e1c`](https://github.com/stdlib-js/stdlib/commit/e8f6e1c7cea96dbe8339a81073b06193dcc3feeb) - **test:** rename variables _(by Athan Reines)_
-   [`13a8d43`](https://github.com/stdlib-js/stdlib/commit/13a8d43f3740e89d7909f1e4eb15fb5e94f6220c) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/some-by` [(#18152)](https://github.com/stdlib-js/stdlib/pull/18152) _(by Philipp Burckhardt)_
-   [`c5ba83e`](https://github.com/stdlib-js/stdlib/commit/c5ba83e4fef2e16738d1f5b5121dc43f14bcd1af) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/to-flippedlr` [(#18153)](https://github.com/stdlib-js/stdlib/pull/18153) _(by Philipp Burckhardt)_
-   [`3127ac8`](https://github.com/stdlib-js/stdlib/commit/3127ac8ffccbe11c75d35619cb46b72ce3174072) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/rot180` [(#18108)](https://github.com/stdlib-js/stdlib/pull/18108) _(by Philipp Burckhardt)_
-   [`d33b247`](https://github.com/stdlib-js/stdlib/commit/d33b24743249a9543ec7adae57f1a4a342eca649) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/flatten-from` [(#18107)](https://github.com/stdlib-js/stdlib/pull/18107) _(by Philipp Burckhardt)_
-   [`9c2a9b2`](https://github.com/stdlib-js/stdlib/commit/9c2a9b2225154b4b93928d42c6c73fba4e107163) - **fix:** support empty ndarrays in `ndarray/base/rot90` and `ndarray/base/rotr90` [(#18163)](https://github.com/stdlib-js/stdlib/pull/18163) _(by Uday Gund, Athan Reines)_
-   [`56c72a9`](https://github.com/stdlib-js/stdlib/commit/56c72a97f7bc4f1ea7156c1e4e739a9aa18f992a) - **docs:** improve doctests for ndarray instances in `ndarray/broadcast-array` [(#18166)](https://github.com/stdlib-js/stdlib/pull/18166) _(by Adarsh Mishra, Athan Reines)_
-   [`c5df42e`](https://github.com/stdlib-js/stdlib/commit/c5df42e4e801a094799a9938468d35e280f39463) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/find-last` [(#18065)](https://github.com/stdlib-js/stdlib/pull/18065) _(by Philipp Burckhardt, Athan Reines)_
-   [`861adca`](https://github.com/stdlib-js/stdlib/commit/861adca398b8ce1b6e52b1c553d27f3168513c7f) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/find` [(#18064)](https://github.com/stdlib-js/stdlib/pull/18064) _(by Philipp Burckhardt, Athan Reines)_
-   [`10ac213`](https://github.com/stdlib-js/stdlib/commit/10ac21391d05cc121dbb0d1009650a6f75302f43) - **fix:** correctly increment index offsets [(#18066)](https://github.com/stdlib-js/stdlib/pull/18066) _(by Uday Gund, Athan Reines)_
-   [`6e9e9cf`](https://github.com/stdlib-js/stdlib/commit/6e9e9cf9530ea0bb5e0a62e50bc655ad26bb186c) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/map` [(#18079)](https://github.com/stdlib-js/stdlib/pull/18079) _(by Meet Ramjiyani)_
-   [`943c6d3`](https://github.com/stdlib-js/stdlib/commit/943c6d3b40a0ad9b52dd282a59b695612f24e26f) - **docs:** update examples [(#18095)](https://github.com/stdlib-js/stdlib/pull/18095) _(by stdlib-bot)_
-   [`f5e434b`](https://github.com/stdlib-js/stdlib/commit/f5e434be37f905d8ec5867626e4525c1185e580d) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/nullary-strided1d-dispatch-factory` [(#17944)](https://github.com/stdlib-js/stdlib/pull/17944) _(by Philipp Burckhardt)_
-   [`ba05bcb`](https://github.com/stdlib-js/stdlib/commit/ba05bcbf6e6541618f7369cdba3ce3006cefe60d) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/nullary-strided1d-dispatch` [(#17913)](https://github.com/stdlib-js/stdlib/pull/17913) _(by Philipp Burckhardt)_
-   [`5d5b540`](https://github.com/stdlib-js/stdlib/commit/5d5b540bdcaed2e30ccf7e4acb363a8f2e3e6b47) - **feat:** add float16 dtype support to `ndarray/slice` [(#15279)](https://github.com/stdlib-js/stdlib/pull/15279) _(by Samarth Kolarkar, Athan Reines)_
-   [`9acc079`](https://github.com/stdlib-js/stdlib/commit/9acc07999ecc626e7139cd064b92c4f126349d63) - **feat:** add float16 dtype support to `ndarray/base/broadcast-scalar` [(#15335)](https://github.com/stdlib-js/stdlib/pull/15335) _(by Samarth Kolarkar)_
-   [`115c788`](https://github.com/stdlib-js/stdlib/commit/115c788f83944eaeb0485f73f16113fcb31b4496) - **feat:** add float16 dtype support to `ndarray/base/data-buffer` [(#15336)](https://github.com/stdlib-js/stdlib/pull/15336) _(by Samarth Kolarkar)_
-   [`17ec4f6`](https://github.com/stdlib-js/stdlib/commit/17ec4f6d54038c780e4ea2d26d9c0034e176657c) - **feat:** add float16 dtype support to `ndarray/from-scalar` [(#15243)](https://github.com/stdlib-js/stdlib/pull/15243) _(by Samarth Kolarkar)_
-   [`8213776`](https://github.com/stdlib-js/stdlib/commit/82137761bb1b5eaa4b099f717685fc0234574fe7) - **feat:** add float16 dtype support to `ndarray/base/ctor` [(#15356)](https://github.com/stdlib-js/stdlib/pull/15356) _(by Divyanshu, Athan Reines)_
-   [`24f9458`](https://github.com/stdlib-js/stdlib/commit/24f945878e0069f0ebdec7d2fbb89eab074bf06c) - **feat:** add `float16` dtype support [(#18049)](https://github.com/stdlib-js/stdlib/pull/18049) _(by harshitazzz)_
-   [`81df16a`](https://github.com/stdlib-js/stdlib/commit/81df16aa6450beacbe9f8aac9ac0d088201fb661) - **docs:** update examples [(#18044)](https://github.com/stdlib-js/stdlib/pull/18044) _(by stdlib-bot)_
-   [`6dc1ce7`](https://github.com/stdlib-js/stdlib/commit/6dc1ce799d2665889b814044684cd17ab4dc3139) - **docs:** update example [(#18045)](https://github.com/stdlib-js/stdlib/pull/18045) _(by stdlib-bot)_
-   [`4c7fb91`](https://github.com/stdlib-js/stdlib/commit/4c7fb9150529d93b9a466d3698c06d2cd745c4b1) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/includes` [(#18027)](https://github.com/stdlib-js/stdlib/pull/18027) _(by Philipp Burckhardt)_
-   [`55fedb1`](https://github.com/stdlib-js/stdlib/commit/55fedb15293e495628902a8ffba16c5201f6250a) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/every` [(#18026)](https://github.com/stdlib-js/stdlib/pull/18026) _(by Philipp Burckhardt)_
-   [`5dbfff3`](https://github.com/stdlib-js/stdlib/commit/5dbfff3ff9ce3e591df200b05db08d3a3d0e7e31) - **chore:** clean-up [(#18019)](https://github.com/stdlib-js/stdlib/pull/18019) _(by Philipp Burckhardt)_
-   [`cf0d24d`](https://github.com/stdlib-js/stdlib/commit/cf0d24d9243616fc7d12a5b32e0c4fe409a4d319) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/nullary` [(#17912)](https://github.com/stdlib-js/stdlib/pull/17912) _(by Philipp Burckhardt)_
-   [`04be480`](https://github.com/stdlib-js/stdlib/commit/04be480747bd04b661d7c6c55f505de217d60b70) - **docs:** improve doctests for ndarray instances in `ndarray/to-fancy` [(#17841)](https://github.com/stdlib-js/stdlib/pull/17841) _(by Kanika Sharma, Athan Reines)_
-   [`5e8c677`](https://github.com/stdlib-js/stdlib/commit/5e8c6778f659cb172189a36042eec6c10a9f2fcc) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/ndarraylike2scalar` [(#17846)](https://github.com/stdlib-js/stdlib/pull/17846) _(by Philipp Burckhardt)_
-   [`ef36535`](https://github.com/stdlib-js/stdlib/commit/ef365358ceddccc4b1b050a1d6627903a1ea1a56) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/includes` [(#17845)](https://github.com/stdlib-js/stdlib/pull/17845) _(by Philipp Burckhardt)_
-   [`f3c58da`](https://github.com/stdlib-js/stdlib/commit/f3c58dac2e169f31ec9c66c28621bb972fd42805) - **docs:** fix incorrect outputs and broken examples [(#17827)](https://github.com/stdlib-js/stdlib/pull/17827) _(by Abhay Siri A M)_
-   [`4742917`](https://github.com/stdlib-js/stdlib/commit/4742917194a45bdba1e3fc7b1887f10bae1b9539) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/find` [(#17803)](https://github.com/stdlib-js/stdlib/pull/17803) _(by Philipp Burckhardt)_
-   [`6306792`](https://github.com/stdlib-js/stdlib/commit/6306792b3ac726163481701c7deb92b701fcc69d) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/ndarraylike2scalar` [(#17985)](https://github.com/stdlib-js/stdlib/pull/17985) _(by Deepak Meena, Athan Reines)_
-   [`3ba3967`](https://github.com/stdlib-js/stdlib/commit/3ba3967c733699a1ae4c1af4fb737f3f592e80d9) - **docs:** update related packages sections [(#17998)](https://github.com/stdlib-js/stdlib/pull/17998) _(by stdlib-bot)_
-   [`912cd92`](https://github.com/stdlib-js/stdlib/commit/912cd92b9cceb663b294f3536af3c55c9d84eb84) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/slice-assign` [(#17927)](https://github.com/stdlib-js/stdlib/pull/17927) _(by Philipp Burckhardt)_
-   [`807ba56`](https://github.com/stdlib-js/stdlib/commit/807ba568df198a77fd9f6315f6e2963708f7c707) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/some` [(#17926)](https://github.com/stdlib-js/stdlib/pull/17926) _(by Philipp Burckhardt)_
-   [`b6f4d93`](https://github.com/stdlib-js/stdlib/commit/b6f4d93726dcaec89033f95a5d4e610d3c95fe66) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/flatten-from-by` [(#17975)](https://github.com/stdlib-js/stdlib/pull/17975) _(by Ronit Sawaiyan)_
-   [`a9bec84`](https://github.com/stdlib-js/stdlib/commit/a9bec8478e9ef0e2bde46e01fe98de1e59496030) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/count-if` [(#17986)](https://github.com/stdlib-js/stdlib/pull/17986) _(by Philipp Burckhardt)_
-   [`45a79a6`](https://github.com/stdlib-js/stdlib/commit/45a79a694ecbf279747dc3d587ee90bdd57459b3) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/count-truthy` [(#17987)](https://github.com/stdlib-js/stdlib/pull/17987) _(by Philipp Burckhardt)_
-   [`99bc6bd`](https://github.com/stdlib-js/stdlib/commit/99bc6bd767f1846de3bca0d5d8577bed6d38a044) - **docs:** fix comment typo [(#17982)](https://github.com/stdlib-js/stdlib/pull/17982) _(by Philipp Burckhardt)_
-   [`ddcfa5f`](https://github.com/stdlib-js/stdlib/commit/ddcfa5f00316fe187b12ef66c659abe6deb8801f) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/concat1d` [(#17965)](https://github.com/stdlib-js/stdlib/pull/17965) _(by Philipp Burckhardt)_
-   [`8adf03c`](https://github.com/stdlib-js/stdlib/commit/8adf03ccaee4f3059281e86f0c66d0ef5752798d) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/any` [(#17964)](https://github.com/stdlib-js/stdlib/pull/17964) _(by Philipp Burckhardt)_
-   [`52d8d58`](https://github.com/stdlib-js/stdlib/commit/52d8d585c2077800b9cb91008f3a7e6cf5afdb0b) - **docs:** update related packages sections [(#17886)](https://github.com/stdlib-js/stdlib/pull/17886) _(by stdlib-bot)_
-   [`2daa3dc`](https://github.com/stdlib-js/stdlib/commit/2daa3dccba55475247d358490ee5f629b93a501b) - **docs:** update example [(#17833)](https://github.com/stdlib-js/stdlib/pull/17833) _(by stdlib-bot)_
-   [`7c03869`](https://github.com/stdlib-js/stdlib/commit/7c038699532db8ba7062229207dc454fc2d9fc91) - **docs:** update examples [(#17834)](https://github.com/stdlib-js/stdlib/pull/17834) _(by stdlib-bot)_
-   [`5ad57b1`](https://github.com/stdlib-js/stdlib/commit/5ad57b15dd6dc00f5f06fad027a928e50959605f) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/fill-by` [(#17802)](https://github.com/stdlib-js/stdlib/pull/17802) _(by Philipp Burckhardt)_
-   [`aa24475`](https://github.com/stdlib-js/stdlib/commit/aa24475f9071cba1a7e1c96a3a16480472dd1b5c) - **docs:** improve doctests for ndarray instances in `ndarray/iter/rows` [(#17792)](https://github.com/stdlib-js/stdlib/pull/17792) _(by Ronit Sawaiyan)_
-   [`25ed583`](https://github.com/stdlib-js/stdlib/commit/25ed58354501fd6167b0ff425a200a20a0a09b48) - **docs:** improve doctests for ndarray instances in `ndarray/base/unary-strided1d-dispatch-factory` [(#17782)](https://github.com/stdlib-js/stdlib/pull/17782) _(by Junaid Momin)_
-   [`8282954`](https://github.com/stdlib-js/stdlib/commit/8282954f30ebafaf780bee50f92ecd460b9d1e39) - **docs:** improve doctests for ndarray instances in `ndarray/iter/columns` [(#17744)](https://github.com/stdlib-js/stdlib/pull/17744) _(by Ronit Sawaiyan)_
-   [`d9cbaec`](https://github.com/stdlib-js/stdlib/commit/d9cbaecdc3a08cd0d2062706a8e9e5cd4bcce96e) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/count-truthy` [(#17746)](https://github.com/stdlib-js/stdlib/pull/17746) _(by Philipp Burckhardt)_
-   [`9003745`](https://github.com/stdlib-js/stdlib/commit/90037459c20e46518b95ba460cfb2e41c553a5b3) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/every` [(#17747)](https://github.com/stdlib-js/stdlib/pull/17747) _(by Philipp Burckhardt)_
-   [`e6c4528`](https://github.com/stdlib-js/stdlib/commit/e6c4528f7ce635ca50083f07a48e1455266906b3) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/some-by` [(#17790)](https://github.com/stdlib-js/stdlib/pull/17790) _(by naman goyal)_
-   [`ff7bfbc`](https://github.com/stdlib-js/stdlib/commit/ff7bfbc2aadbfbea39b2ed424ba33596deec2b47) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/every-by` [(#17770)](https://github.com/stdlib-js/stdlib/pull/17770) _(by Philipp Burckhardt)_
-   [`8412216`](https://github.com/stdlib-js/stdlib/commit/841221620bc7d6fef156ee48cc38343ad2592849) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/fill` [(#17771)](https://github.com/stdlib-js/stdlib/pull/17771) _(by Philipp Burckhardt)_
-   [`0153054`](https://github.com/stdlib-js/stdlib/commit/0153054dcc623cec0d88e6086e92f99ccbfbd2d9) - **fix:** use correct loop bounds in 4d kernels [(#17730)](https://github.com/stdlib-js/stdlib/pull/17730) _(by Madhav Sai)_
-   [`e34df36`](https://github.com/stdlib-js/stdlib/commit/e34df36ed3c94c53e1bb5ca195d4e56a4f3e957d) - **fix:** ensure correct stride delta calculation for column-major 2d arrays [(#17724)](https://github.com/stdlib-js/stdlib/pull/17724) _(by Madhav Sai)_
-   [`f7d5432`](https://github.com/stdlib-js/stdlib/commit/f7d54320b431fc6b174a67d88e531cf7412c71eb) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/count-if` [(#17679)](https://github.com/stdlib-js/stdlib/pull/17679) _(by Philipp Burckhardt)_
-   [`800f0d4`](https://github.com/stdlib-js/stdlib/commit/800f0d456c35ce15f43248ab046da99905c0df2c) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/count-falsy` [(#17678)](https://github.com/stdlib-js/stdlib/pull/17678) _(by Philipp Burckhardt)_
-   [`24c5bb2`](https://github.com/stdlib-js/stdlib/commit/24c5bb2678f832c3bc6b1d45910b74e184d62be5) - **docs:** update related packages sections [(#17652)](https://github.com/stdlib-js/stdlib/pull/17652) _(by stdlib-bot)_
-   [`9e2243e`](https://github.com/stdlib-js/stdlib/commit/9e2243eff3e0907c53fe7fe18be56e1f31022b79) - **fix:** handle boolean ndarrays in `ndarray/base/includes` [(#17619)](https://github.com/stdlib-js/stdlib/pull/17619) _(by Madhav Sai)_
-   [`5e1efc8`](https://github.com/stdlib-js/stdlib/commit/5e1efc8909220db45d598e1339821bca5be79940) - **docs:** update example [(#17625)](https://github.com/stdlib-js/stdlib/pull/17625) _(by stdlib-bot)_
-   [`ad781e2`](https://github.com/stdlib-js/stdlib/commit/ad781e204e89ad26f48d69cd8c6229caef178dc3) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/binary` [(#17564)](https://github.com/stdlib-js/stdlib/pull/17564) _(by Philipp Burckhardt)_
-   [`55218a4`](https://github.com/stdlib-js/stdlib/commit/55218a42bdf38584dca33205e0bcefc60f992b30) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/atleast3d` [(#17563)](https://github.com/stdlib-js/stdlib/pull/17563) _(by Philipp Burckhardt)_
-   [`59896a8`](https://github.com/stdlib-js/stdlib/commit/59896a8eb837f3830751da31c71b84725f26edd6) - **docs:** update related packages sections [(#17587)](https://github.com/stdlib-js/stdlib/pull/17587) _(by stdlib-bot)_
-   [`317887f`](https://github.com/stdlib-js/stdlib/commit/317887f38846bde68a050bfe3d803e56c3a631d3) - **docs:** update examples [(#17592)](https://github.com/stdlib-js/stdlib/pull/17592) _(by stdlib-bot)_
-   [`c99ad12`](https://github.com/stdlib-js/stdlib/commit/c99ad12610ea4ba9bee3227fd27ae736a43fa9b9) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/assign-scalar` [(#17536)](https://github.com/stdlib-js/stdlib/pull/17536) _(by Philipp Burckhardt)_
-   [`8d635a6`](https://github.com/stdlib-js/stdlib/commit/8d635a6925cddcfcba3f4142d29b0ce8b70d63ca) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/any-by` [(#17535)](https://github.com/stdlib-js/stdlib/pull/17535) _(by Philipp Burckhardt)_
-   [`2b4ba0b`](https://github.com/stdlib-js/stdlib/commit/2b4ba0baa5c524bff8de7d3836a8d13e4bc72c3c) - **docs:** update related packages sections [(#17553)](https://github.com/stdlib-js/stdlib/pull/17553) _(by stdlib-bot)_
-   [`7e0f23a`](https://github.com/stdlib-js/stdlib/commit/7e0f23ab42915170826df3f44123f11ea5fbd50d) - **docs:** update examples [(#17556)](https://github.com/stdlib-js/stdlib/pull/17556) _(by stdlib-bot)_
-   [`bc2d4d4`](https://github.com/stdlib-js/stdlib/commit/bc2d4d436e9bed93375f99bbdb6192e09e30b811) - **docs:** improve doctests for ndarray instances in `ndarray/slice-dimension-from` [(#17435)](https://github.com/stdlib-js/stdlib/pull/17435) _(by Deepak Meena)_
-   [`78f1b27`](https://github.com/stdlib-js/stdlib/commit/78f1b277edb778d36474efa5153069a7155f220a) - **docs:** update related packages sections [(#17456)](https://github.com/stdlib-js/stdlib/pull/17456) _(by stdlib-bot)_
-   [`5bdfb30`](https://github.com/stdlib-js/stdlib/commit/5bdfb3049af4f69103f3b576cbb9e8572d5616de) - **docs:** update examples [(#17331)](https://github.com/stdlib-js/stdlib/pull/17331) _(by stdlib-bot)_
-   [`64ddf8e`](https://github.com/stdlib-js/stdlib/commit/64ddf8ee6ff0d5f5c60bfa9ba23151df29c45fc5) - **docs:** improve doctests for ndarray instances in `ndarray/slice-dimension` [(#17307)](https://github.com/stdlib-js/stdlib/pull/17307) _(by Subhankar satpathy)_
-   [`c88f8cc`](https://github.com/stdlib-js/stdlib/commit/c88f8cc1615cb606522a19004cd8246a5a680fdd) - **chore:** clean-up [(#17296)](https://github.com/stdlib-js/stdlib/pull/17296) _(by Philipp Burckhardt)_
-   [`81d1714`](https://github.com/stdlib-js/stdlib/commit/81d1714c12b92530e74846de77593325ca2d11a9) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/base/any` [(#17301)](https://github.com/stdlib-js/stdlib/pull/17301) _(by Philipp Burckhardt)_
-   [`e470bdc`](https://github.com/stdlib-js/stdlib/commit/e470bdcffab52fa1ee5e6222036306180214297e) - **docs:** improve doctests for ndarray instances in `ndarray/reverse-dimension` [(#17230)](https://github.com/stdlib-js/stdlib/pull/17230) _(by Subhankar satpathy)_
-   [`e244acb`](https://github.com/stdlib-js/stdlib/commit/e244acbbe298b55c803ea45318d2e4095e417989) - **docs:** improve doctests for ndarray instances in `ndarray/includes` [(#17247)](https://github.com/stdlib-js/stdlib/pull/17247) _(by naman goyal)_
-   [`5d8a12a`](https://github.com/stdlib-js/stdlib/commit/5d8a12a6d67bd8633e212754eadacabb4bdd7904) - **refactor:** replace `Object` with `Record<string, unknown>` [(#12631)](https://github.com/stdlib-js/stdlib/pull/12631) _(by Philipp Burckhardt)_
-   [`0cb5f65`](https://github.com/stdlib-js/stdlib/commit/0cb5f6598f25a6652972198e0483b1a2626ba3e0) - **fix:** constrain output dtype against the output element type [(#12630)](https://github.com/stdlib-js/stdlib/pull/12630) _(by Philipp Burckhardt)_
-   [`aa0b7f5`](https://github.com/stdlib-js/stdlib/commit/aa0b7f5b374662fabca9f5a4819907b0008563cf) - **docs:** add missing comments [(#17251)](https://github.com/stdlib-js/stdlib/pull/17251) _(by Philipp Burckhardt)_
-   [`a662fdb`](https://github.com/stdlib-js/stdlib/commit/a662fdb4749930cb56502414a391bb6ee3c85b8d) - **docs:** update related packages sections [(#17284)](https://github.com/stdlib-js/stdlib/pull/17284) _(by stdlib-bot)_
-   [`cfffd20`](https://github.com/stdlib-js/stdlib/commit/cfffd20e4d31023fa16d835bef7bb00ad7693c41) - **docs:** update related packages sections [(#17264)](https://github.com/stdlib-js/stdlib/pull/17264) _(by stdlib-bot)_
-   [`b2c57cc`](https://github.com/stdlib-js/stdlib/commit/b2c57ccf2c715eb0d1711b4240e38e03957fb2c4) - **docs:** add missing comments [(#17244)](https://github.com/stdlib-js/stdlib/pull/17244) _(by Philipp Burckhardt)_
-   [`506212f`](https://github.com/stdlib-js/stdlib/commit/506212f87f084bc2f135e2a68dbb73ed522b2ba4) - **docs:** update examples [(#17064)](https://github.com/stdlib-js/stdlib/pull/17064) _(by stdlib-bot)_
-   [`a54e235`](https://github.com/stdlib-js/stdlib/commit/a54e235ba9ae65129863ba555b93f44aad2fc5d1) - **docs:** update related packages sections [(#17098)](https://github.com/stdlib-js/stdlib/pull/17098) _(by stdlib-bot)_
-   [`68f25e1`](https://github.com/stdlib-js/stdlib/commit/68f25e10ba33863bc5970525af9001b387d8e63c) - **docs:** update related packages sections [(#17024)](https://github.com/stdlib-js/stdlib/pull/17024) _(by stdlib-bot)_
-   [`e4ac014`](https://github.com/stdlib-js/stdlib/commit/e4ac014044261f1693dc5e68aecb9eb7a2c22834) - **docs:** improve doctests for ndarray instances in `ndarray/base/copy` [(#17043)](https://github.com/stdlib-js/stdlib/pull/17043) _(by UJJWAL RAJ)_
-   [`91d4140`](https://github.com/stdlib-js/stdlib/commit/91d41400d1788ce88066b54dbf3f3f28b91953f4) - **docs:** update examples [(#16970)](https://github.com/stdlib-js/stdlib/pull/16970) _(by stdlib-bot)_
-   [`307a541`](https://github.com/stdlib-js/stdlib/commit/307a54178d580d14a71c512b940f8009702a970a) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/rot90` [(#16947)](https://github.com/stdlib-js/stdlib/pull/16947) _(by Anshu Raj Bisoyi)_
-   [`8350d2c`](https://github.com/stdlib-js/stdlib/commit/8350d2c677a821a6ddc59613f8cc48f003852f20) - **docs:** improve doctests for ndarray instances in `ndarray/base/from-scalar-like` [(#16960)](https://github.com/stdlib-js/stdlib/pull/16960) _(by Tanu Saini)_
-   [`0e4e7bd`](https://github.com/stdlib-js/stdlib/commit/0e4e7bd53071a057ecfa46a35ee658e6f9c91414) - **docs:** improve doctests for ndarray instances in `ndarray/base/unary-reduce-strided1d-dispatch-factory` [(#16962)](https://github.com/stdlib-js/stdlib/pull/16962) _(by Tanu Saini)_
-   [`770946e`](https://github.com/stdlib-js/stdlib/commit/770946ef6d4e54321b1b5fa40b3c253e3949b85c) - **docs:** improve doctests for ndarray instances in `ndarray/base/unary-reduce-strided1d-dispatch` [(#16961)](https://github.com/stdlib-js/stdlib/pull/16961) _(by Tanu Saini)_
-   [`3a9b137`](https://github.com/stdlib-js/stdlib/commit/3a9b13710e4993d12c6ba586fcfab960d2fdc8df) - **docs:** improve doctests for ndarray instances in `ndarray/base/unary-reduce-strided1d-dispatch-by` [(#16963)](https://github.com/stdlib-js/stdlib/pull/16963) _(by Tanu Saini)_
-   [`ddd5084`](https://github.com/stdlib-js/stdlib/commit/ddd50846fc15fb45e2023a71d5fc4b0c40df9d60) - **docs:** improve doctests for ndarray instances in `ndarray/base/unary-reduce-strided1d-dispatch-by-factory` [(#16964)](https://github.com/stdlib-js/stdlib/pull/16964) _(by Tanu Saini)_
-   [`2fed713`](https://github.com/stdlib-js/stdlib/commit/2fed713a78e525fc5af8c335a93a63e52860ad60) - **docs:** update related packages sections [(#16912)](https://github.com/stdlib-js/stdlib/pull/16912) _(by stdlib-bot)_
-   [`3ecdfe3`](https://github.com/stdlib-js/stdlib/commit/3ecdfe39090275f99e4c4f66b3867cb104065312) - **docs:** update examples [(#16916)](https://github.com/stdlib-js/stdlib/pull/16916) _(by stdlib-bot)_
-   [`f8092f9`](https://github.com/stdlib-js/stdlib/commit/f8092f9549829fc21dc67604e36448e581b95643) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/atleast1d` [(#16908)](https://github.com/stdlib-js/stdlib/pull/16908) _(by Aryan Sachin, Athan Reines)_
-   [`78e0d9b`](https://github.com/stdlib-js/stdlib/commit/78e0d9bb304030d2ef3c4437b42b859b1372a233) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/atleast2d` [(#16909)](https://github.com/stdlib-js/stdlib/pull/16909) _(by Aryan Sachin, Athan Reines)_
-   [`7ba61d6`](https://github.com/stdlib-js/stdlib/commit/7ba61d67c6ce82f426526cd7b446eb6976d8863f) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/some` [(#16781)](https://github.com/stdlib-js/stdlib/pull/16781) _(by Aditya Kumar, Athan Reines)_
-   [`554abf2`](https://github.com/stdlib-js/stdlib/commit/554abf2839e5f142a8c14dbd61725a4c08951684) - **docs:** improve doctests for ndarray instances in `ndarray/base/from-scalar` [(#16906)](https://github.com/stdlib-js/stdlib/pull/16906) _(by Tanu Saini, Athan Reines)_
-   [`48ab300`](https://github.com/stdlib-js/stdlib/commit/48ab300334d4b4275a2af7a26ac490d0fcb2abbc) - **docs:** improve doctests for ndarray instances in `ndarray/count-if` [(#16905)](https://github.com/stdlib-js/stdlib/pull/16905) _(by Tanu Saini)_
-   [`166a24a`](https://github.com/stdlib-js/stdlib/commit/166a24a18c739cd5e0f1eb23271158fd26e33170) - **chore:** fix C lint errors [(#16797)](https://github.com/stdlib-js/stdlib/pull/16797) _(by Kartik, Athan Reines)_
-   [`934bf95`](https://github.com/stdlib-js/stdlib/commit/934bf95fa3e7ec1755d77a79778b2dec68729d28) - **docs:** improve doctests for ndarray instances in `ndarray/any` [(#16861)](https://github.com/stdlib-js/stdlib/pull/16861) _(by Tanu Saini)_
-   [`b4c4d47`](https://github.com/stdlib-js/stdlib/commit/b4c4d47fa9cf2a46290970782f367c624b67f95c) - **docs:** improve doctests for ndarray instances in `ndarray/count-truthy` [(#16862)](https://github.com/stdlib-js/stdlib/pull/16862) _(by Tanu Saini)_
-   [`9c7467e`](https://github.com/stdlib-js/stdlib/commit/9c7467e627f9c1e94424730d8639b72d31a43200) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/reverse` [(#16876)](https://github.com/stdlib-js/stdlib/pull/16876) _(by Anshu Raj Bisoyi)_
-   [`2169d31`](https://github.com/stdlib-js/stdlib/commit/2169d31b2cee31f34fd752625d5547d9b4b8b867) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/transpose` [(#16877)](https://github.com/stdlib-js/stdlib/pull/16877) _(by Anshu Raj Bisoyi)_
-   [`6ed241e`](https://github.com/stdlib-js/stdlib/commit/6ed241e3c6efe0650b8ceaa02ee7af84200caa06) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/rotr90` [(#16878)](https://github.com/stdlib-js/stdlib/pull/16878) _(by Anshu Raj Bisoyi)_
-   [`b4c71e0`](https://github.com/stdlib-js/stdlib/commit/b4c71e050447cb4726c457388d250a862d1c99a2) - **chore:** clean-up [(#16778)](https://github.com/stdlib-js/stdlib/pull/16778) _(by Philipp Burckhardt)_
-   [`991f143`](https://github.com/stdlib-js/stdlib/commit/991f1436b29d5952349dcbe85c0aa07ee8ee0714) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/fill` [(#16864)](https://github.com/stdlib-js/stdlib/pull/16864) _(by Anshu Raj Bisoyi)_
-   [`2c0dbf0`](https://github.com/stdlib-js/stdlib/commit/2c0dbf0d2b788bff40bd946a6369e6d41ec95b1a) - **docs:** update related packages sections [(#16865)](https://github.com/stdlib-js/stdlib/pull/16865) _(by stdlib-bot)_
-   [`39b1b9d`](https://github.com/stdlib-js/stdlib/commit/39b1b9da52f879e7f52e0fbc39637ff9eca2f474) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/last` [(#16873)](https://github.com/stdlib-js/stdlib/pull/16873) _(by Anshu Raj Bisoyi)_
-   [`31c547d`](https://github.com/stdlib-js/stdlib/commit/31c547d4a71638a711a603041a617a2d798d0e5b) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/fill-by` [(#16874)](https://github.com/stdlib-js/stdlib/pull/16874) _(by Anshu Raj Bisoyi)_
-   [`bcc2730`](https://github.com/stdlib-js/stdlib/commit/bcc2730944b82cc069bfa738445d46e64cc9ee56) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/diagonal` [(#16875)](https://github.com/stdlib-js/stdlib/pull/16875) _(by Anshu Raj Bisoyi)_
-   [`496150c`](https://github.com/stdlib-js/stdlib/commit/496150cde586c4919fb2c10c52bf0dc5dbcea394) - **docs:** fix example in `ndarray/base/buffer` [(#16831)](https://github.com/stdlib-js/stdlib/pull/16831) _(by Philipp Burckhardt)_
-   [`b14e270`](https://github.com/stdlib-js/stdlib/commit/b14e270903419b45420ccb6fe5a5056817dda0ba) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/first` [(#16849)](https://github.com/stdlib-js/stdlib/pull/16849) _(by Anshu Raj Bisoyi)_
-   [`283d0b4`](https://github.com/stdlib-js/stdlib/commit/283d0b4f2f4645f184c8de5bd535259f6be9336c) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/at` [(#16850)](https://github.com/stdlib-js/stdlib/pull/16850) _(by Anshu Raj Bisoyi)_
-   [`144b822`](https://github.com/stdlib-js/stdlib/commit/144b822bdbd692ce36bfa7aade68875b9e977a82) - **docs:** update related packages sections [(#16773)](https://github.com/stdlib-js/stdlib/pull/16773) _(by stdlib-bot)_
-   [`b67b566`](https://github.com/stdlib-js/stdlib/commit/b67b5668ac082fccf229d76d02f61b3da2696b30) - **chore:** fix C lint errors [(#16464)](https://github.com/stdlib-js/stdlib/pull/16464) _(by raus7n, Athan Reines)_
-   [`72c8d20`](https://github.com/stdlib-js/stdlib/commit/72c8d20cfe2826cb4655262f366f67ff5e9244d2) - **docs:** update related packages sections [(#16738)](https://github.com/stdlib-js/stdlib/pull/16738) _(by stdlib-bot)_
-   [`8590cdf`](https://github.com/stdlib-js/stdlib/commit/8590cdf9c8367c2a310e8c54af00d1473dceafd1) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/flipud` [(#16747)](https://github.com/stdlib-js/stdlib/pull/16747) _(by Kartik)_
-   [`9706bb4`](https://github.com/stdlib-js/stdlib/commit/9706bb4910e1076db787d97793d931b21c6d6844) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/rotl90` [(#16726)](https://github.com/stdlib-js/stdlib/pull/16726) _(by Kartik)_
-   [`c81c256`](https://github.com/stdlib-js/stdlib/commit/c81c256207c0084057c4bea529489a2ba94339b5) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/to-reversed` [(#16727)](https://github.com/stdlib-js/stdlib/pull/16727) _(by Kartik)_
-   [`5edc9dd`](https://github.com/stdlib-js/stdlib/commit/5edc9dd5fef62c060c71f880745c3aa0f936fb21) - **docs:** update related packages sections [(#16731)](https://github.com/stdlib-js/stdlib/pull/16731) _(by stdlib-bot)_
-   [`54bdd06`](https://github.com/stdlib-js/stdlib/commit/54bdd06c4ea2c4ff401cbfa40ca953d13ebb8184) - **docs:** update related packages sections [(#16699)](https://github.com/stdlib-js/stdlib/pull/16699) _(by stdlib-bot)_
-   [`1664e13`](https://github.com/stdlib-js/stdlib/commit/1664e13a3939bd3baefc43fd0a84a4a30998044f) - **test:** use dedicated zero-dimensional tensor constructor in `ndarray/fliplr` [(#16692)](https://github.com/stdlib-js/stdlib/pull/16692) _(by Kartik)_
-   [`5f2fd5a`](https://github.com/stdlib-js/stdlib/commit/5f2fd5ad621095b8b7dd65434f6090d9b042a3cb) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`f873e68`](https://github.com/stdlib-js/stdlib/commit/f873e681e61566c217b927df4f17eac64e0e5108) - **docs:** update related packages sections [(#16681)](https://github.com/stdlib-js/stdlib/pull/16681) _(by stdlib-bot)_
-   [`04df932`](https://github.com/stdlib-js/stdlib/commit/04df93287fb44ab4c5c0d9adf6a840067aa3da47) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`3361449`](https://github.com/stdlib-js/stdlib/commit/33614496a0eb06b7e87b906296815f606b3e3df7) - **docs:** update Markdown equation SVGs _(by stdlib-bot)_
-   [`9762912`](https://github.com/stdlib-js/stdlib/commit/9762912fe45c974b627d541f35f95be4b5551296) - **docs:** update related packages sections [(#16666)](https://github.com/stdlib-js/stdlib/pull/16666) _(by stdlib-bot)_
-   [`7d91d9e`](https://github.com/stdlib-js/stdlib/commit/7d91d9e30b91232fc38e80efa2058405069296bc) - **docs:** update example [(#16670)](https://github.com/stdlib-js/stdlib/pull/16670) _(by stdlib-bot)_
-   [`da42829`](https://github.com/stdlib-js/stdlib/commit/da42829a85a53e5778d5b18121d5e1a693fb4817) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/base/assign-diagonal` [(#16656)](https://github.com/stdlib-js/stdlib/pull/16656) _(by Yug Bhatia)_
-   [`d5434ac`](https://github.com/stdlib-js/stdlib/commit/d5434ac9b601cb01e221fa4826d564e8fa1bd8c7) - **chore:** clean-up [(#16657)](https://github.com/stdlib-js/stdlib/pull/16657) _(by Philipp Burckhardt)_
-   [`9c9b170`](https://github.com/stdlib-js/stdlib/commit/9c9b1705cb6c6a445c2a013d652999dab5aaedbc) - **feat:** update `ndarray` TypeScript declarations [(#16652)](https://github.com/stdlib-js/stdlib/pull/16652) _(by stdlib-bot)_
-   [`c206a48`](https://github.com/stdlib-js/stdlib/commit/c206a48d66681f9d6a5b9dab0c02fbc2288d77fc) - **docs:** update namespace table of contents [(#16653)](https://github.com/stdlib-js/stdlib/pull/16653) _(by stdlib-bot)_
-   [`3c78e19`](https://github.com/stdlib-js/stdlib/commit/3c78e1903e9cb9199a2a2848c405b2d1bede1222) - **chore:** clean-up [(#16641)](https://github.com/stdlib-js/stdlib/pull/16641) _(by Philipp Burckhardt)_
-   [`65ec04e`](https://github.com/stdlib-js/stdlib/commit/65ec04e4966521d0c1e6027dba83b15c46a683c3) - **feat:** add `tensor3d` to namespace _(by Athan Reines)_
-   [`b97b41a`](https://github.com/stdlib-js/stdlib/commit/b97b41a0b9f08772d2f363b6eb8b602874da1ebe) - **feat:** add `ndarray/tensor3d` namespace _(by Athan Reines)_
-   [`83e5d93`](https://github.com/stdlib-js/stdlib/commit/83e5d93d53aa2188c13ba93038773c74b56ff06e) - **test:** update message _(by Athan Reines)_
-   [`a689981`](https://github.com/stdlib-js/stdlib/commit/a689981649c29481176007abf6ce818dff53a10d) - **feat:** add `ndarray/tensor3d/ctor` [(#14960)](https://github.com/stdlib-js/stdlib/pull/14960) _(by Prashant Kumar Yadav, Athan Reines)_
-   [`ce981c2`](https://github.com/stdlib-js/stdlib/commit/ce981c228d1aa2c2da9106b4bce116433e817eac) - **feat:** update `ndarray/tensor0d` TypeScript declarations [(#16634)](https://github.com/stdlib-js/stdlib/pull/16634) _(by stdlib-bot)_
-   [`8532612`](https://github.com/stdlib-js/stdlib/commit/8532612665e25b12626b5b4fee18aa396ba95502) - **feat:** update `ndarray` TypeScript declarations [(#16633)](https://github.com/stdlib-js/stdlib/pull/16633) _(by stdlib-bot)_
-   [`f91b31b`](https://github.com/stdlib-js/stdlib/commit/f91b31b6f7b190b4929ec93cd691416e5db67db3) - **docs:** update namespace table of contents [(#16635)](https://github.com/stdlib-js/stdlib/pull/16635) _(by stdlib-bot)_
-   [`d722907`](https://github.com/stdlib-js/stdlib/commit/d72290787e2a51cf49a7d43291511ab9a29cad45) - **feat:** add `tensor0d` to namespace _(by Athan Reines)_
-   [`a3ad26b`](https://github.com/stdlib-js/stdlib/commit/a3ad26b5be1c7c0d0216e69965ce2771e0f971c0) - **feat:** add `ndarray/tensor0d` namespace _(by Athan Reines)_
-   [`d5bf322`](https://github.com/stdlib-js/stdlib/commit/d5bf3221f8e6f11678eee433e472e09865b5b69a) - **feat:** add `ndarray/tensor0d/complex64` _(by Athan Reines)_
-   [`5ba84ab`](https://github.com/stdlib-js/stdlib/commit/5ba84ab16f4569c2b04b4b78c226f117095b04e8) - **feat:** add `ndarray/tensor0d/complex128` _(by Athan Reines)_
-   [`18f8b36`](https://github.com/stdlib-js/stdlib/commit/18f8b361aea512caf30db01aceb7ad5a064e7826) - **feat:** add `ndarray/tensor0d/complex-ctor-factory` _(by Athan Reines)_
-   [`c6d6ec7`](https://github.com/stdlib-js/stdlib/commit/c6d6ec7d0b07b172c5c8979ab2afe549c1defce9) - **docs:** update examples [(#16621)](https://github.com/stdlib-js/stdlib/pull/16621) _(by stdlib-bot)_
-   [`2ce3f05`](https://github.com/stdlib-js/stdlib/commit/2ce3f051d209438e0bf3fe18d687e9512c7d97a2) - **docs:** update namespace table of contents [(#16622)](https://github.com/stdlib-js/stdlib/pull/16622) _(by stdlib-bot)_
-   [`4773c5e`](https://github.com/stdlib-js/stdlib/commit/4773c5ec48446ddd3d28ed950431fdf090d21167) - **chore:** fix C lint errors [(#16302)](https://github.com/stdlib-js/stdlib/pull/16302) _(by Abhist)_
-   [`ee5f1ef`](https://github.com/stdlib-js/stdlib/commit/ee5f1ef4d20cdcd27b422482317a520dee1133e2) - **docs:** improve doctests for ndarray instances [(#16595)](https://github.com/stdlib-js/stdlib/pull/16595) _(by Mustansir-06)_
-   [`0319376`](https://github.com/stdlib-js/stdlib/commit/03193764064c422b0ace35f3f089fd49c1aec152) - **fix:** avoid object mutation [(#16605)](https://github.com/stdlib-js/stdlib/pull/16605) _(by Philipp Burckhardt)_
-   [`22880c8`](https://github.com/stdlib-js/stdlib/commit/22880c8d011ac4501b5865f7e585ce90edca397c) - **docs:** update related packages sections [(#16603)](https://github.com/stdlib-js/stdlib/pull/16603) _(by stdlib-bot)_
-   [`85c48dd`](https://github.com/stdlib-js/stdlib/commit/85c48ddd6e29dfb09cc226ee0153d538887abba5) - **docs:** fix invalid options argument [(#16617)](https://github.com/stdlib-js/stdlib/pull/16617) _(by Philipp Burckhardt)_
-   [`c4d7f3c`](https://github.com/stdlib-js/stdlib/commit/c4d7f3c4f755409c050c5134679a426490822528) - **docs:** fix note [(#16615)](https://github.com/stdlib-js/stdlib/pull/16615) _(by Philipp Burckhardt)_
-   [`38bf4b0`](https://github.com/stdlib-js/stdlib/commit/38bf4b047336d7f8ea5f2e7e2c35833cb9e2801d) - **style:** re-enable lint rule _(by Athan Reines)_
-   [`8fdfc05`](https://github.com/stdlib-js/stdlib/commit/8fdfc055836accd006230bc256e10050cac1a791) - **feat:** add `ndarray/tensor0d/generic` _(by Athan Reines)_
-   [`6f65743`](https://github.com/stdlib-js/stdlib/commit/6f65743249f66fdf7d82a8d648d83c55823deec2) - **docs:** update ToC _(by Athan Reines)_
-   [`275a44f`](https://github.com/stdlib-js/stdlib/commit/275a44f333680cbe55c2c0e9e6fed1e8e145c4b6) - **docs:** update ToC _(by Athan Reines)_
-   [`65ff481`](https://github.com/stdlib-js/stdlib/commit/65ff481a01f761a7b48f0c3cc8520e6969923832) - **feat:** add `ndarray/tensor0d/bool` _(by Athan Reines)_
-   [`9802722`](https://github.com/stdlib-js/stdlib/commit/9802722baf05354cc3b66de292154536d80e0a93) - **feat:** add `ndarray/tensor0d/uint8c` _(by Athan Reines)_
-   [`b081db7`](https://github.com/stdlib-js/stdlib/commit/b081db7f6dbf53a2e5bf34da305e5881e0db8bdb) - **feat:** add `ndarray/tensor0d/uint8` _(by Athan Reines)_
-   [`00a9659`](https://github.com/stdlib-js/stdlib/commit/00a96597dc2873ca436de2cd8980defa42f75eb3) - **feat:** add `ndarray/tensor0d/int8` _(by Athan Reines)_
-   [`237afe4`](https://github.com/stdlib-js/stdlib/commit/237afe446eb242edbb14db96d40c5989ac11253f) - **feat:** add `ndarray/tensor0d/uint16` _(by Athan Reines)_
-   [`96c32d8`](https://github.com/stdlib-js/stdlib/commit/96c32d8950936f81982432d03c5d086c57e8129b) - **feat:** add `ndarray/tensor0d/int16` _(by Athan Reines)_
-   [`91cf90c`](https://github.com/stdlib-js/stdlib/commit/91cf90c2eeb9a00f43eedc715764775993efebfd) - **feat:** add `ndarray/tensor0d/uint32` _(by Athan Reines)_
-   [`de2bf24`](https://github.com/stdlib-js/stdlib/commit/de2bf241adef6bb07d32909211b2c766ac2f6ffb) - **docs:** add note _(by Athan Reines)_
-   [`03f4b2a`](https://github.com/stdlib-js/stdlib/commit/03f4b2a0740bf11da329b5239352e8f7a1090d1d) - **feat:** add `ndarray/tensor0d/int32` _(by Athan Reines)_
-   [`41baa32`](https://github.com/stdlib-js/stdlib/commit/41baa3254676a8ff1b3f7e407a1e7593cefe131c) - **feat:** add `ndarray/tensor0d/float32` _(by Athan Reines)_
-   [`1621270`](https://github.com/stdlib-js/stdlib/commit/162127080cd86985ce4a9a60187ccf16d6084ca2) - **feat:** add `ndarray/tensor0d/float64` _(by Athan Reines)_
-   [`5687475`](https://github.com/stdlib-js/stdlib/commit/5687475d0d8d3e28445bbd0d94a3cdde85994f33) - **feat:** add `ndarray/tensor0d/ctor-factory` _(by Athan Reines)_
-   [`3f46f00`](https://github.com/stdlib-js/stdlib/commit/3f46f0081eafad0fd248a74f5437197a6fe8b1b4) - **docs:** fix description _(by Athan Reines)_
-   [`2ab87b3`](https://github.com/stdlib-js/stdlib/commit/2ab87b34f5d8e2877f1840846e6912d261ca234b) - **fix:** ensure correct type signatures and clarify calling conventions _(by Athan Reines)_
-   [`f61ba13`](https://github.com/stdlib-js/stdlib/commit/f61ba134d7c13aacce9b4767b40bd47a5b8f46f6) - **test:** remove uncommon use case _(by Athan Reines)_
-   [`2bf2cdb`](https://github.com/stdlib-js/stdlib/commit/2bf2cdbca4b101d079c1b98dee6fd2ae2cf9f862) - **test:** remove uncommon test case _(by Athan Reines)_
-   [`40613b0`](https://github.com/stdlib-js/stdlib/commit/40613b0942edea1eba56f4b64b48b484b3aa03cd) - **feat:** add `ndarray/tensor0d/ctor` _(by Athan Reines)_
-   [`a5ddb0f`](https://github.com/stdlib-js/stdlib/commit/a5ddb0f1f03b1d4f071106e42e32ed1bdb879e9e) - **bench:** fix descriptions _(by Athan Reines)_
-   [`33a1445`](https://github.com/stdlib-js/stdlib/commit/33a14455673bc84bcea929e922ea4cd25535144a) - **bench:** fix descriptions _(by Athan Reines)_
-   [`8c62aac`](https://github.com/stdlib-js/stdlib/commit/8c62aac9b0454456b97b4c72d5a063bd9c029a16) - **docs:** add missing option _(by Athan Reines)_
-   [`69bd527`](https://github.com/stdlib-js/stdlib/commit/69bd5273f5c84a6a383262289bb30c63038f7b4d) - **docs:** add missing option _(by Athan Reines)_
-   [`a008980`](https://github.com/stdlib-js/stdlib/commit/a0089803c3f7275dcb16153e7ef53f0f2ab277c7) - **fix:** ensure support for zero-dimensional ndarrays _(by Athan Reines)_
-   [`5f8dbe2`](https://github.com/stdlib-js/stdlib/commit/5f8dbe264e7f17b1a2193786ce116b1e06c688be) - **docs:** update related packages sections [(#16591)](https://github.com/stdlib-js/stdlib/pull/16591) _(by stdlib-bot)_
-   [`c53f49c`](https://github.com/stdlib-js/stdlib/commit/c53f49c75348870ded7499e59cd10d5d3cc8db78) - **chore:** clean-up [(#16551)](https://github.com/stdlib-js/stdlib/pull/16551) _(by Philipp Burckhardt)_
-   [`bafbcb6`](https://github.com/stdlib-js/stdlib/commit/bafbcb6e7dc530cd56d9d8bada7e56a3d52f6ea9) - **docs:** update related packages sections [(#16542)](https://github.com/stdlib-js/stdlib/pull/16542) _(by stdlib-bot)_
-   [`737b1e3`](https://github.com/stdlib-js/stdlib/commit/737b1e35c49adc276baa4fef67bc7c7d5e6af21d) - **docs:** remove stray parenthesis [(#16521)](https://github.com/stdlib-js/stdlib/pull/16521) _(by Philipp Burckhardt)_
-   [`5b4cd9e`](https://github.com/stdlib-js/stdlib/commit/5b4cd9e37f7c7af8f89c75942e5128fa808043d5) - **docs:** update namespace table of contents [(#16517)](https://github.com/stdlib-js/stdlib/pull/16517) _(by stdlib-bot)_
-   [`d2cc6ff`](https://github.com/stdlib-js/stdlib/commit/d2cc6ff125bf0bc7a48439e12aa624eac2bbbdaf) - **feat:** update `ndarray/matrix` TypeScript declarations [(#16516)](https://github.com/stdlib-js/stdlib/pull/16516) _(by stdlib-bot)_
-   [`d87ead6`](https://github.com/stdlib-js/stdlib/commit/d87ead6d0f8f86d8bb4b09da50c6088c34278195) - **docs:** rename variable _(by Athan Reines)_
-   [`19527da`](https://github.com/stdlib-js/stdlib/commit/19527da88483518e607e4d1d28999af141830090) - **feat:** add `GenericMatrix` to namespace _(by Athan Reines)_
-   [`7680dcc`](https://github.com/stdlib-js/stdlib/commit/7680dcc7ef06b3253ad49b8fc96a46dfd4457d2b) - **feat:** add `ndarray/matrix/generic` _(by Athan Reines)_
-   [`9b0a318`](https://github.com/stdlib-js/stdlib/commit/9b0a318e484a1db9cb78380ac8fc823a2865e3ae) - **docs:** remove non-applicable buffer parameters [(#16489)](https://github.com/stdlib-js/stdlib/pull/16489) _(by Philipp Burckhardt)_
-   [`7349dff`](https://github.com/stdlib-js/stdlib/commit/7349dffeddd90289879f06e70acc1be8544af75b) - **style:** add missing whitespace [(#16507)](https://github.com/stdlib-js/stdlib/pull/16507) _(by Philipp Burckhardt)_
-   [`7cf5642`](https://github.com/stdlib-js/stdlib/commit/7cf56423a8fe3e959bd334981a00f8428d086127) - **chore:** clean-up [(#16491)](https://github.com/stdlib-js/stdlib/pull/16491) _(by Philipp Burckhardt)_
-   [`5ac82c2`](https://github.com/stdlib-js/stdlib/commit/5ac82c211f327c00e3872364bdb1dcad1d64f387) - **feat:** update `ndarray/base` TypeScript declarations [(#16481)](https://github.com/stdlib-js/stdlib/pull/16481) _(by stdlib-bot)_
-   [`7d7b621`](https://github.com/stdlib-js/stdlib/commit/7d7b6213e0d98e5f145a8848a70f6395c81d90f1) - **docs:** update `ndarray` TypeScript declarations [(#16482)](https://github.com/stdlib-js/stdlib/pull/16482) _(by stdlib-bot)_
-   [`dc28a63`](https://github.com/stdlib-js/stdlib/commit/dc28a63a1295e33f138bafa3cf41f30168ddd198) - **feat:** update `ndarray/vector` TypeScript declarations [(#16484)](https://github.com/stdlib-js/stdlib/pull/16484) _(by stdlib-bot)_
-   [`bb0fd7d`](https://github.com/stdlib-js/stdlib/commit/bb0fd7d3307c311d40a1707b7719a4c5234d5800) - **docs:** update namespace table of contents [(#16485)](https://github.com/stdlib-js/stdlib/pull/16485) _(by stdlib-bot)_
-   [`306998e`](https://github.com/stdlib-js/stdlib/commit/306998e8acf2c85c48b8277771f35bac438fc8b8) - **feat:** add `GenericVector` to namespace _(by Athan Reines)_
-   [`df6a746`](https://github.com/stdlib-js/stdlib/commit/df6a74632f48f3b94ccef066c3a681afd135e55e) - **style:** remove unused lint rule _(by Athan Reines)_
-   [`d7bef11`](https://github.com/stdlib-js/stdlib/commit/d7bef113249f11e582a5282f9ce2402129391229) - **feat:** add `ndarray/vector/generic` _(by Athan Reines)_
-   [`d0d8e26`](https://github.com/stdlib-js/stdlib/commit/d0d8e26ce806b50d11397f4bf75269b6b4adee66) - **chore:** clean-up [(#16436)](https://github.com/stdlib-js/stdlib/pull/16436) _(by Philipp Burckhardt, Athan Reines)_
-   [`78ad2fa`](https://github.com/stdlib-js/stdlib/commit/78ad2fa5dbb12ce808dec93197d5343745ff91b8) - **docs:** normalize trailing newlines in REPL help texts [(#16420)](https://github.com/stdlib-js/stdlib/pull/16420) _(by Philipp Burckhardt)_
-   [`b7ad899`](https://github.com/stdlib-js/stdlib/commit/b7ad8998c9f914b92976cf5c4cdc860572bd87dd) - **chore:** clean-up [(#16437)](https://github.com/stdlib-js/stdlib/pull/16437) _(by Philipp Burckhardt)_
-   [`ac11a37`](https://github.com/stdlib-js/stdlib/commit/ac11a377e7fbdaf11c0f40687d758c020963d985) - **docs:** update related packages sections [(#16455)](https://github.com/stdlib-js/stdlib/pull/16455) _(by stdlib-bot)_
-   [`897b63e`](https://github.com/stdlib-js/stdlib/commit/897b63e264ce221ec0afd71c2c137dc2442f4588) - **refactor:** replace explicit `for` loop _(by Athan Reines)_
-   [`5178645`](https://github.com/stdlib-js/stdlib/commit/51786453bb62ce9732ee935cd5a9e9b16c267415) - **feat:** add `ndarraylikes2objects` to namespace _(by Athan Reines)_
-   [`b2c3ac9`](https://github.com/stdlib-js/stdlib/commit/b2c3ac9152d0ba245aa07a9655c942ea3f1883ab) - **feat:** add `ndarray/base/ndarraylikes2objects` _(by Athan Reines)_
-   [`7be6477`](https://github.com/stdlib-js/stdlib/commit/7be64773404680cd10096e9cac6b27d3a589ff94) - **docs:** update namespace table of contents [(#16417)](https://github.com/stdlib-js/stdlib/pull/16417) _(by stdlib-bot)_
-   [`a5dc07d`](https://github.com/stdlib-js/stdlib/commit/a5dc07d4ab8be29e661050e3fc389936a8748423) - **feat:** update `ndarray` TypeScript declarations [(#16415)](https://github.com/stdlib-js/stdlib/pull/16415) _(by stdlib-bot)_
-   [`b14ef36`](https://github.com/stdlib-js/stdlib/commit/b14ef366ffe43bc1ff1fe26fffc842ce6d8d4448) - **feat:** update `ndarray/matrix` TypeScript declarations [(#16414)](https://github.com/stdlib-js/stdlib/pull/16414) _(by stdlib-bot)_
-   [`af38320`](https://github.com/stdlib-js/stdlib/commit/af38320f6f68ac48ee6232ef5cdc71382c582605) - **refactor:** use external utility _(by Athan Reines)_
-   [`5f1e253`](https://github.com/stdlib-js/stdlib/commit/5f1e2532583d201353eae6288d960850a2f49cde) - **refactor:** use external utility _(by Athan Reines)_
-   [`39c730d`](https://github.com/stdlib-js/stdlib/commit/39c730d6c760d7ff8a2d2c328cabeecac6bae9bb) - **chore:** clean-up _(by Athan Reines)_
-   [`2d7198f`](https://github.com/stdlib-js/stdlib/commit/2d7198fb01e7deee5f53b4303762c8a350f4ee8a) - **style:** add missing space _(by Athan Reines)_
-   [`d0b1fab`](https://github.com/stdlib-js/stdlib/commit/d0b1fabb02e286febe24892faa5c96b978ff3637) - **feat:** add `arraybuffer2ndarray` to namespace _(by Athan Reines)_
-   [`d918587`](https://github.com/stdlib-js/stdlib/commit/d9185877385673e815d7e822c62f949bb3713b58) - **docs:** remove obsolete annotation _(by Athan Reines)_
-   [`2f24c6d`](https://github.com/stdlib-js/stdlib/commit/2f24c6d5da9b65e862d9def45bc8a0cd2e2df9de) - **feat:** add `ndarray/from-arraybuffer` _(by Athan Reines)_
-   [`c4bb8b8`](https://github.com/stdlib-js/stdlib/commit/c4bb8b8621ad88b594bc7e458c7ba89f6332689e) - **feat:** add `BooleanMatrix` to namespace _(by Athan Reines)_
-   [`d395cea`](https://github.com/stdlib-js/stdlib/commit/d395cea8dd7f16102f633debea6c12cee9fa4d15) - **feat:** add `ndarray/matrix/bool` _(by Athan Reines)_
-   [`1f53e6b`](https://github.com/stdlib-js/stdlib/commit/1f53e6b37e3190c6731a08bfafb4ad13b177ae2d) - **feat:** add `Uint8ClampedMatrix` to namespace _(by Athan Reines)_
-   [`22a7b03`](https://github.com/stdlib-js/stdlib/commit/22a7b030c2609878957dd3faf6b0ea82047177dd) - **feat:** add `ndarray/matrix/uint8c` _(by Athan Reines)_
-   [`9c73d47`](https://github.com/stdlib-js/stdlib/commit/9c73d474fd2c2db3dd6ed7e878d6fb7f9bc37bbb) - **feat:** add `Uint8Matrix` to namespace _(by Athan Reines)_
-   [`2796522`](https://github.com/stdlib-js/stdlib/commit/2796522c0e92010eca67fc5777b338f053cc6949) - **feat:** add `ndarray/matrix/uint8` _(by Athan Reines)_
-   [`076901c`](https://github.com/stdlib-js/stdlib/commit/076901c672593ebd8c51ea92d80257164ff473e7) - **feat:** add `Int8Matrix` to namespace _(by Athan Reines)_
-   [`3d3964d`](https://github.com/stdlib-js/stdlib/commit/3d3964d2989150c60a947c8e79fb1303b47ca57a) - **feat:** add `ndarray/matrix/int8` _(by Athan Reines)_
-   [`7cf9cbb`](https://github.com/stdlib-js/stdlib/commit/7cf9cbb58cd7ba3416fb243be57d7779d57c7770) - **docs:** update namespace table of contents [(#16395)](https://github.com/stdlib-js/stdlib/pull/16395) _(by stdlib-bot)_
-   [`3feb10e`](https://github.com/stdlib-js/stdlib/commit/3feb10e049fe73e8266d330bd3db05f347386b16) - **feat:** update `ndarray/matrix` TypeScript declarations [(#16392)](https://github.com/stdlib-js/stdlib/pull/16392) _(by stdlib-bot)_
-   [`925ccb5`](https://github.com/stdlib-js/stdlib/commit/925ccb5f7f70f2de33d753bca8195bf6eda56acb) - **feat:** add `Uint16Matrix` to namespace _(by Athan Reines)_
-   [`620f4d8`](https://github.com/stdlib-js/stdlib/commit/620f4d87c96842943e7583bfe6928228fb0a9a79) - **feat:** add `ndarray/matrix/uint16` _(by Athan Reines)_
-   [`64e7d22`](https://github.com/stdlib-js/stdlib/commit/64e7d22e736e929315a849ba947b478577640ab2) - **feat:** add `Uint32Matrix` to namespace _(by Athan Reines)_
-   [`22c2a39`](https://github.com/stdlib-js/stdlib/commit/22c2a397c181117aef125afc4428930bbed69f89) - **feat:** add `ndarray/matrix/uint32` _(by Athan Reines)_
-   [`5ec3677`](https://github.com/stdlib-js/stdlib/commit/5ec3677ec638bc4b1540b2e63383db29b9176fa0) - **feat:** add `Int16Matrix` to namespace _(by Athan Reines)_
-   [`55f408c`](https://github.com/stdlib-js/stdlib/commit/55f408c209620b8388bfce4cc589a6014bc9377d) - **feat:** add `ndarray/matrix/int16` _(by Athan Reines)_
-   [`ba46149`](https://github.com/stdlib-js/stdlib/commit/ba46149422a16b27a335d67a06b42240f4e21828) - **docs:** update examples [(#16375)](https://github.com/stdlib-js/stdlib/pull/16375) _(by stdlib-bot)_
-   [`0ce2da2`](https://github.com/stdlib-js/stdlib/commit/0ce2da2397c0bf3eedfc348cb407edb6a058d556) - **docs:** improve doctests for ndarray instances in `ndarray/slice-from` [(#16236)](https://github.com/stdlib-js/stdlib/pull/16236) _(by Yashvardhan Thanvi)_
-   [`9d53beb`](https://github.com/stdlib-js/stdlib/commit/9d53bebc7c1108f38d715347a50a8395e2e177b6) - **chore:** fix C lint errors [(#16316)](https://github.com/stdlib-js/stdlib/pull/16316) _(by navenavelimargam)_
-   [`99a1674`](https://github.com/stdlib-js/stdlib/commit/99a1674e90c2e3a536c8659f394ac36f617e794e) - **docs:** update examples [(#16100)](https://github.com/stdlib-js/stdlib/pull/16100) _(by stdlib-bot)_
-   [`8f62240`](https://github.com/stdlib-js/stdlib/commit/8f622403b8f6ff3781a17dc7ceb077e341e91aa3) - **docs:** clean-up [(#16084)](https://github.com/stdlib-js/stdlib/pull/16084) _(by Philipp Burckhardt)_
-   [`2f63119`](https://github.com/stdlib-js/stdlib/commit/2f6311946a3be5d683c91f74553f3c473f8f77fb) - **feat:** add float16 dtype support to `ndarray/find` [(#15867)](https://github.com/stdlib-js/stdlib/pull/15867) _(by Samarth Kolarkar)_
-   [`ca323e3`](https://github.com/stdlib-js/stdlib/commit/ca323e326feb01b5c07999206dab493c66f925ef) - **feat:** add float16 dtype support to `ndarray/to-locale-string` [(#15869)](https://github.com/stdlib-js/stdlib/pull/15869) _(by Samarth Kolarkar)_
-   [`03dc637`](https://github.com/stdlib-js/stdlib/commit/03dc637c88649be394fe826eda0ca395f5698ff3) - **feat:** add float16 dtype support to `ndarray/to-string` [(#15870)](https://github.com/stdlib-js/stdlib/pull/15870) _(by Samarth Kolarkar)_
-   [`40e6a9e`](https://github.com/stdlib-js/stdlib/commit/40e6a9e4cc2d941aa2c62c6365c1351ff139850e) - **feat:** add float16 dtype support to `ndarray/from-scalar-like` [(#15244)](https://github.com/stdlib-js/stdlib/pull/15244) _(by Samarth Kolarkar)_
-   [`81645db`](https://github.com/stdlib-js/stdlib/commit/81645db64e0d7a9d27a59850ae50001534edb809) - **feat:** update `ndarray/base` TypeScript declarations [(#15838)](https://github.com/stdlib-js/stdlib/pull/15838) _(by stdlib-bot)_
-   [`ba2b826`](https://github.com/stdlib-js/stdlib/commit/ba2b8265baf1b23a75e26fc890488691501edb67) - **docs:** update example [(#16075)](https://github.com/stdlib-js/stdlib/pull/16075) _(by stdlib-bot)_
-   [`76fd996`](https://github.com/stdlib-js/stdlib/commit/76fd996a6129ea7c663b0ac89fc65480698241c2) - **docs:** update namespace table of contents [(#16076)](https://github.com/stdlib-js/stdlib/pull/16076) _(by stdlib-bot)_
-   [`8bb3f86`](https://github.com/stdlib-js/stdlib/commit/8bb3f86957c4e8455b87dc8c9fddd3979d6e811a) - **refactor:** add support for dtype objects and use accessor APIs _(by Athan Reines)_
-   [`26b285d`](https://github.com/stdlib-js/stdlib/commit/26b285db598be2101b46d89455bf42f613c75c88) - **refactor:** add support for dtype objects and use accessor functions _(by Athan Reines)_
-   [`34d2773`](https://github.com/stdlib-js/stdlib/commit/34d2773f7e2158200c658a8ee9a025a47aac7b44) - **refactor:** add support for dtype objects _(by Athan Reines)_
-   [`38ed71c`](https://github.com/stdlib-js/stdlib/commit/38ed71c59a49f19f15970e304ad5c9845d02ff2f) - **refactor:** update tests and examples to use accessor APIs _(by Athan Reines)_
-   [`489e3ab`](https://github.com/stdlib-js/stdlib/commit/489e3ab218cb5c6da7ade17cddd942303ab5585f) - **fix:** account for \"empty\" 0d ndarrays _(by Athan Reines)_
-   [`96ed2fa`](https://github.com/stdlib-js/stdlib/commit/96ed2faff14d10a798f3d84d267a26e7a78b0759) - **fix:** return loop permutation indices from `ndarray/base/*loop-interchange-order` packages [(#15812)](https://github.com/stdlib-js/stdlib/pull/15812) _(by Kaustubh Patange)_
-   [`85f3d87`](https://github.com/stdlib-js/stdlib/commit/85f3d878b126107b24ba09fd08bea53307422087) - **feat:** add float16 dtype support to `ndarray/base/empty-like` [(#15739)](https://github.com/stdlib-js/stdlib/pull/15739) _(by Samarth Kolarkar)_
-   [`ce01d62`](https://github.com/stdlib-js/stdlib/commit/ce01d62f42a0f04f16f413f93dea56794a601211) - **feat:** add float16 dtype support to `ndarray/base/from-array` [(#15742)](https://github.com/stdlib-js/stdlib/pull/15742) _(by Samarth Kolarkar)_
-   [`745b7b2`](https://github.com/stdlib-js/stdlib/commit/745b7b23ad7c544eeaa33344aae3e79ba3404062) - **feat:** add float16 dtype support to `ndarray/base/from-scalar` [(#15743)](https://github.com/stdlib-js/stdlib/pull/15743) _(by Samarth Kolarkar)_
-   [`2e4d8af`](https://github.com/stdlib-js/stdlib/commit/2e4d8af6edb78e37812c0f124cb0fda43cee720f) - **feat:** add float16 dtype support to `ndarray/slice-from` [(#15744)](https://github.com/stdlib-js/stdlib/pull/15744) _(by Samarth Kolarkar)_
-   [`682a1f9`](https://github.com/stdlib-js/stdlib/commit/682a1f9c78b6af207258e6211089f76ceb3e8e44) - **feat:** add float16 dtype support to `ndarray/slice-to` [(#15747)](https://github.com/stdlib-js/stdlib/pull/15747) _(by Samarth Kolarkar)_
-   [`126c9e0`](https://github.com/stdlib-js/stdlib/commit/126c9e007c306e49041977eab2bb6c14d1ad3500) - **feat:** add float16 dtype support to `ndarray/slice-dimension-to` [(#15749)](https://github.com/stdlib-js/stdlib/pull/15749) _(by Samarth Kolarkar)_
-   [`3388e07`](https://github.com/stdlib-js/stdlib/commit/3388e077358cc0b59470c80634283489e004affa) - **feat:** add float16 dtype support to `ndarray/slice-dimension-from` [(#15748)](https://github.com/stdlib-js/stdlib/pull/15748) _(by Samarth Kolarkar)_
-   [`0ee3933`](https://github.com/stdlib-js/stdlib/commit/0ee3933432578899483151dd85a35fc7f4f0e5f9) - **chore:** clean-up [(#15652)](https://github.com/stdlib-js/stdlib/pull/15652) _(by Philipp Burckhardt)_
-   [`32c09fd`](https://github.com/stdlib-js/stdlib/commit/32c09fd471df83a82ff9dcb5ccf08684555c0d5e) - **refactor:** resolve consensus memory layout _(by Athan Reines)_
-   [`100ca4c`](https://github.com/stdlib-js/stdlib/commit/100ca4c8d76ab8b40dfbb30bbbe77e86a2221a81) - **refactor:** resolve consensus order _(by Athan Reines)_
-   [`e152ec2`](https://github.com/stdlib-js/stdlib/commit/e152ec2a7c7aa789bf3eaf483398768457930b62) - **feat:** add `ndarray/base/kernels/generic/ternary-strided1d/unblocked` [(#15630)](https://github.com/stdlib-js/stdlib/pull/15630) _(by Kaustubh Patange)_
-   [`0fc57ae`](https://github.com/stdlib-js/stdlib/commit/0fc57ae60dd9acfefb3dc8cc9d489a02190a4936) - **docs:** fix description [(#15322)](https://github.com/stdlib-js/stdlib/pull/15322) _(by Philipp Burckhardt)_
-   [`25aa58a`](https://github.com/stdlib-js/stdlib/commit/25aa58ae7756fbb2460bb9f423fa9467b3f9acf2) - **feat:** add `ndarray/base/kernels/generic/ternary-strided1d/blocked` [(#15558)](https://github.com/stdlib-js/stdlib/pull/15558) _(by Kaustubh Patange)_
-   [`69c38fa`](https://github.com/stdlib-js/stdlib/commit/69c38fa9260e20a3204415f6a41638728da1ef62) - **test:** avoid out-of-memory error [(#15536)](https://github.com/stdlib-js/stdlib/pull/15536) _(by Philipp Burckhardt)_
-   [`02791af`](https://github.com/stdlib-js/stdlib/commit/02791af708223481dfa7739251892a6e5644977b) - **feat:** add float16 dtype support to `ndarray/base/slice-to` [(#15531)](https://github.com/stdlib-js/stdlib/pull/15531) _(by Samarth Kolarkar)_
-   [`736ac5e`](https://github.com/stdlib-js/stdlib/commit/736ac5eb4396e350e060df6008acaffb1b8c994a) - **feat:** add float16 dtype support to `ndarray/base/slice-dimension-to` [(#15530)](https://github.com/stdlib-js/stdlib/pull/15530) _(by Samarth Kolarkar)_
-   [`dd7e84b`](https://github.com/stdlib-js/stdlib/commit/dd7e84bf3221965bfc4a985abaed16d01a25b67b) - **feat:** add float16 dtype support to `ndarray/base/slice-dimension-from` [(#15529)](https://github.com/stdlib-js/stdlib/pull/15529) _(by Samarth Kolarkar)_
-   [`4d16cdd`](https://github.com/stdlib-js/stdlib/commit/4d16cdd8dbff71baa354d084f6b7a41713531141) - **feat:** add float16 dtype support to `ndarray/base/slice-dimension` [(#15527)](https://github.com/stdlib-js/stdlib/pull/15527) _(by Samarth Kolarkar)_
-   [`af5669c`](https://github.com/stdlib-js/stdlib/commit/af5669ca33f3f6e54f761853d1ed040d24f7012c) - **feat:** add float16 dtype support to `ndarray/base/slice-assign` [(#15525)](https://github.com/stdlib-js/stdlib/pull/15525) _(by Samarth Kolarkar)_
-   [`e08bfd5`](https://github.com/stdlib-js/stdlib/commit/e08bfd50feecb0c5eef906ed97405b5b47cbce03) - **feat:** add float16 dtype support to `ndarray/base/slice-from` [(#15524)](https://github.com/stdlib-js/stdlib/pull/15524) _(by Samarth Kolarkar)_
-   [`8da0d15`](https://github.com/stdlib-js/stdlib/commit/8da0d154e408d6cd6b3381341173e8c41eac7e59) - **chore:** clean-up [(#15455)](https://github.com/stdlib-js/stdlib/pull/15455) _(by Philipp Burckhardt)_
-   [`c97de20`](https://github.com/stdlib-js/stdlib/commit/c97de2026feb870549fec4a547af9889583b9e99) - **feat:** add float16 dtype support to `ndarray/base/slice` [(#15522)](https://github.com/stdlib-js/stdlib/pull/15522) _(by Samarth Kolarkar, Athan Reines)_
-   [`048df54`](https://github.com/stdlib-js/stdlib/commit/048df548cefa6a5c9e2330cf542e9b8169b73ffc) - **feat:** add float16 dtype support to `ndarray/base/zeros-like` [(#15495)](https://github.com/stdlib-js/stdlib/pull/15495) _(by Samarth Kolarkar)_
-   [`9d3c25e`](https://github.com/stdlib-js/stdlib/commit/9d3c25e472f5a38d2cb39182b3ccd306802a0276) - **feat:** add float16 dtype support to `ndarray/base/transpose` [(#15496)](https://github.com/stdlib-js/stdlib/pull/15496) _(by Samarth Kolarkar)_
-   [`13dd490`](https://github.com/stdlib-js/stdlib/commit/13dd4907d9a897cffce419ff738b46f74708d19b) - **feat:** add float16 dtype support to `ndarray/base/ones-like` [(#15494)](https://github.com/stdlib-js/stdlib/pull/15494) _(by Samarth Kolarkar)_
-   [`123c0ed`](https://github.com/stdlib-js/stdlib/commit/123c0edfad02840cbe876c40338841990f426836) - **feat:** add float16 dtype support to `ndarray/base/nans-like` [(#15449)](https://github.com/stdlib-js/stdlib/pull/15449) _(by Samarth Kolarkar)_
-   [`91244cd`](https://github.com/stdlib-js/stdlib/commit/91244cd87e3d571a51ffd1de7a793ebcbec83147) - **feat:** add float16 dtype support to `ndarray/base/full` [(#15429)](https://github.com/stdlib-js/stdlib/pull/15429) _(by Samarth Kolarkar)_
-   [`2283ae0`](https://github.com/stdlib-js/stdlib/commit/2283ae09157f485a937f0aa62b91f3a56a112b9b) - **feat:** add float16 dtype support to `ndarray/base/ones` [(#15432)](https://github.com/stdlib-js/stdlib/pull/15432) _(by Samarth Kolarkar)_
-   [`19ba44c`](https://github.com/stdlib-js/stdlib/commit/19ba44c6719287a70a9127663ed554d1493c737b) - **feat:** add float16 dtype support to `ndarray/base/full-by` [(#15433)](https://github.com/stdlib-js/stdlib/pull/15433) _(by Samarth Kolarkar)_
-   [`2e195f2`](https://github.com/stdlib-js/stdlib/commit/2e195f2882e753e2f467ff5b0049467c70151062) - **feat:** add float16 dtype support to `ndarray/base/nans` [(#15434)](https://github.com/stdlib-js/stdlib/pull/15434) _(by Samarth Kolarkar)_
-   [`4e396e9`](https://github.com/stdlib-js/stdlib/commit/4e396e96156bc653142e560ce866c0d0978bdf83) - **chore:** clean-up [(#15425)](https://github.com/stdlib-js/stdlib/pull/15425) _(by Philipp Burckhardt)_
-   [`5f6b7b3`](https://github.com/stdlib-js/stdlib/commit/5f6b7b35889c91d3183477fce13c5e15c6320d92) - **feat:** add `ndarray/base/kernels/generic/binary-strided1d/blocked` [(#14939)](https://github.com/stdlib-js/stdlib/pull/14939) _(by Kaustubh Patange)_
-   [`71758bb`](https://github.com/stdlib-js/stdlib/commit/71758bb364a856a954baa9b7661d5d2da6172ea2) - **docs:** fix description [(#15265)](https://github.com/stdlib-js/stdlib/pull/15265) _(by Philipp Burckhardt, Athan Reines)_
-   [`46f04eb`](https://github.com/stdlib-js/stdlib/commit/46f04ebe040918f014194ef90470f39c866ce712) - **feat:** add float16 dtype support to `ndarray/ones` [(#15276)](https://github.com/stdlib-js/stdlib/pull/15276) _(by Samarth Kolarkar)_
-   [`920106e`](https://github.com/stdlib-js/stdlib/commit/920106e17dd93027fac9d9648bc0303c8aabfbb8) - **feat:** add support for `float16` data type [(#15340)](https://github.com/stdlib-js/stdlib/pull/15340) _(by stdlib-bot)_
-   [`51a1812`](https://github.com/stdlib-js/stdlib/commit/51a1812de06d6c40a104be53b92515c8e6fb9809) - **feat:** add float16 dtype support to `ndarray/ones-like` [(#15277)](https://github.com/stdlib-js/stdlib/pull/15277) _(by Samarth Kolarkar)_
-   [`f6e94bd`](https://github.com/stdlib-js/stdlib/commit/f6e94bdde9601a2e893feb6c30f6c07a0d97a220) - **feat:** add float16 dtype support to `ndarray/reject` [(#15278)](https://github.com/stdlib-js/stdlib/pull/15278) _(by Samarth Kolarkar)_
-   [`ae93ffd`](https://github.com/stdlib-js/stdlib/commit/ae93ffdb56d57bce3ebbe8564269cff5a461ef03) - **feat:** add float16 dtype support to `ndarray/zeros-like` [(#15280)](https://github.com/stdlib-js/stdlib/pull/15280) _(by Samarth Kolarkar)_
-   [`c278d13`](https://github.com/stdlib-js/stdlib/commit/c278d135f0b97e37321d9c7ff4e65421029670e5) - **feat:** add float16 dtype support to `ndarray/base/empty` [(#15282)](https://github.com/stdlib-js/stdlib/pull/15282) _(by Samarth Kolarkar)_
-   [`13c6723`](https://github.com/stdlib-js/stdlib/commit/13c6723b3f9f5cb9aa3169eadaeb88e03be5e23c) - **feat:** add float16 dtype support to `ndarray/min-dtype` [(#15290)](https://github.com/stdlib-js/stdlib/pull/15290) _(by Samarth Kolarkar)_
-   [`abd365a`](https://github.com/stdlib-js/stdlib/commit/abd365a80596e407afc42fe806b2c113857423d4) - **feat:** add float16 dtype support to `ndarray/filter-map` [(#15234)](https://github.com/stdlib-js/stdlib/pull/15234) _(by Samarth Kolarkar)_
-   [`551a13c`](https://github.com/stdlib-js/stdlib/commit/551a13c30bc3e5d0079e2163a759a037481b58ff) - **feat:** add float16 dtype support to `ndarray/for-each` [(#15236)](https://github.com/stdlib-js/stdlib/pull/15236) _(by Samarth Kolarkar)_
-   [`4ba080a`](https://github.com/stdlib-js/stdlib/commit/4ba080a0f00815a1e00c81a0a063724b4cedc268) - **feat:** add float16 dtype support to `ndarray/nans-like` [(#15252)](https://github.com/stdlib-js/stdlib/pull/15252) _(by Samarth Kolarkar)_
-   [`83e2790`](https://github.com/stdlib-js/stdlib/commit/83e2790a1e95b65d969b50cbe9da03a7623d98cf) - **feat:** add float16 dtype support to `ndarray/nans` [(#15251)](https://github.com/stdlib-js/stdlib/pull/15251) _(by Samarth Kolarkar)_
-   [`a2aaa2b`](https://github.com/stdlib-js/stdlib/commit/a2aaa2b22422a3b5db27fb5ce0b50ba5c0023fe1) - **feat:** add float16 dtype support to `ndarray/map` [(#15250)](https://github.com/stdlib-js/stdlib/pull/15250) _(by Samarth Kolarkar)_
-   [`24f7b25`](https://github.com/stdlib-js/stdlib/commit/24f7b25084a90d7d02896ae1086b90b6869a9b15) - **feat:** add float16 dtype support to `ndarray/filter` [(#15232)](https://github.com/stdlib-js/stdlib/pull/15232) _(by Samarth Kolarkar)_
-   [`b116ddc`](https://github.com/stdlib-js/stdlib/commit/b116ddc030b397cc478e69e37cec904d41db4fdf) - **feat:** add float16 dtype support to `ndarray/empty` [(#15181)](https://github.com/stdlib-js/stdlib/pull/15181) _(by Samarth Kolarkar)_
-   [`024e902`](https://github.com/stdlib-js/stdlib/commit/024e9026cf58fa31b126ae55a345bd5617d915ec) - **feat:** add float16 dtype support to `ndarray/empty-like` [(#15231)](https://github.com/stdlib-js/stdlib/pull/15231) _(by Samarth Kolarkar)_
-   [`e28d7ee`](https://github.com/stdlib-js/stdlib/commit/e28d7ee417cd3699f300aa98a85cecce04f7d0ef) - **feat:** add float16 dtype support to `ndarray/base/zeros` [(#15225)](https://github.com/stdlib-js/stdlib/pull/15225) _(by Samarth Kolarkar)_
-   [`3c55bd8`](https://github.com/stdlib-js/stdlib/commit/3c55bd8f2b9fb04d340260ab7feab7eb7cdf4417) - **feat:** add float16 dtype support to `ndarray/data-buffer` [(#15164)](https://github.com/stdlib-js/stdlib/pull/15164) _(by Samarth Kolarkar)_
-   [`9b2637c`](https://github.com/stdlib-js/stdlib/commit/9b2637cb621d008ed179885ca15168b94cfecb1c) - **feat:** add float16 dtype support to `ndarray/zeros` [(#15158)](https://github.com/stdlib-js/stdlib/pull/15158) _(by Samarth Kolarkar)_
-   [`e64166c`](https://github.com/stdlib-js/stdlib/commit/e64166c9bb7f3d6096dfef4b5f3f7c62c120fd88) - **feat:** add float16 dtype support to `ndarray/broadcast-scalar-like` [(#15111)](https://github.com/stdlib-js/stdlib/pull/15111) _(by Samarth Kolarkar)_
-   [`f81ddda`](https://github.com/stdlib-js/stdlib/commit/f81dddadcdeafa69216905f7dffc8a79e70d6e67) - **docs:** improve doctests for ndarray instances in `ndarray/fill-by` [(#15020)](https://github.com/stdlib-js/stdlib/pull/15020) _(by Utsav)_
-   [`b12e737`](https://github.com/stdlib-js/stdlib/commit/b12e737d6cef93809aea329aef4da83bf1837296) - **docs:** update namespace table of contents [(#14994)](https://github.com/stdlib-js/stdlib/pull/14994) _(by stdlib-bot)_
-   [`1529efe`](https://github.com/stdlib-js/stdlib/commit/1529efe2e5217bfa815e0a89b8d836b36a410c7a) - **feat:** update `ndarray` TypeScript declarations [(#14993)](https://github.com/stdlib-js/stdlib/pull/14993) _(by stdlib-bot)_
-   [`c21221c`](https://github.com/stdlib-js/stdlib/commit/c21221c1a4ec8709eaca86aa5acc984e4aafda6d) - **fix:** add missing option validation [(#14966)](https://github.com/stdlib-js/stdlib/pull/14966) _(by JoyBoy, Athan Reines)_
-   [`7653b18`](https://github.com/stdlib-js/stdlib/commit/7653b18ee4d74e86124032cdf000203d1e558a86) - **feat:** add `matrix` to namespace _(by Athan Reines)_
-   [`be36019`](https://github.com/stdlib-js/stdlib/commit/be36019c78e6304d7e559901c58a5b24fbb07053) - **docs:** update examples [(#14799)](https://github.com/stdlib-js/stdlib/pull/14799) _(by stdlib-bot)_
-   [`b126777`](https://github.com/stdlib-js/stdlib/commit/b126777091a2719d9e696dee87e45bf2969e6160) - **feat:** add `ndarray/base/kernels/generic/binary-strided1d/unblocked` [(#14666)](https://github.com/stdlib-js/stdlib/pull/14666) _(by Kaustubh Patange, Athan Reines)_
-   [`94baa72`](https://github.com/stdlib-js/stdlib/commit/94baa7245ca3209bd034016a425003ff7b6bef0a) - **docs:** fix signatures _(by Athan Reines)_
-   [`3204ab8`](https://github.com/stdlib-js/stdlib/commit/3204ab81d60dfd78a502332789aa9b0ecba885ba) - **docs:** fix signatures _(by Athan Reines)_
-   [`b85b700`](https://github.com/stdlib-js/stdlib/commit/b85b700a1d17ab443d70df3a52606fb0311dbf0d) - **docs:** improve doctests for ndarray instances in `ndarray/slice` [(#14771)](https://github.com/stdlib-js/stdlib/pull/14771) _(by Aryan Sharma, Athan Reines)_
-   [`605a537`](https://github.com/stdlib-js/stdlib/commit/605a5375f8473e0308402f3209912fcd80ef7298) - **chore:** fix JavaScript lint errors [(#14575)](https://github.com/stdlib-js/stdlib/pull/14575) _(by Georgefifth, Athan Reines)_
-   [`0282793`](https://github.com/stdlib-js/stdlib/commit/0282793a6bb7d1c5ef415b12a244cd195a6b4c93) - **test:** rename variable _(by Athan Reines)_
-   [`5c85690`](https://github.com/stdlib-js/stdlib/commit/5c85690727b15b52407f568d850f03356879dc23) - **feat:** export individual kernels _(by Athan Reines)_
-   [`f9d7e87`](https://github.com/stdlib-js/stdlib/commit/f9d7e877336831440a5f7730b75825535f55e637) - **feat:** export individual kernels _(by Athan Reines)_
-   [`d9249d2`](https://github.com/stdlib-js/stdlib/commit/d9249d20cfec52a4742a02008c4c84d8b92d612a) - **feat:** add `ndarray/base/clip-upper-index` [(#14556)](https://github.com/stdlib-js/stdlib/pull/14556) _(by Muhammad Haris)_
-   [`fdbc822`](https://github.com/stdlib-js/stdlib/commit/fdbc82241f30438af95d53f451c1c4cd4523859f) - **chore:** remove unnecessary `format` calls [(#14520)](https://github.com/stdlib-js/stdlib/pull/14520) _(by Philipp Burckhardt)_
-   [`668ccdd`](https://github.com/stdlib-js/stdlib/commit/668ccdd7e8a924d21f431ca83782bb8f6af724f2) - **fix:** add missing arguments to `format` calls [(#14517)](https://github.com/stdlib-js/stdlib/pull/14517) _(by Philipp Burckhardt)_
-   [`cb7c674`](https://github.com/stdlib-js/stdlib/commit/cb7c674be0615fb38e4ddcdec80c52581b224e25) - **feat:** update `ndarray/base` TypeScript declarations [(#14464)](https://github.com/stdlib-js/stdlib/pull/14464) _(by stdlib-bot)_
-   [`c5d553b`](https://github.com/stdlib-js/stdlib/commit/c5d553b67e4bd6497dc2b99ee8787b54b1e3e761) - **docs:** update namespace table of contents [(#14465)](https://github.com/stdlib-js/stdlib/pull/14465) _(by stdlib-bot)_
-   [`5500b7c`](https://github.com/stdlib-js/stdlib/commit/5500b7c8f280c02568ed9bfac2f01ae22324b82f) - **feat:** add `clipIndex` to namespace _(by Athan Reines)_
-   [`d681a2e`](https://github.com/stdlib-js/stdlib/commit/d681a2e7667990b06abb08a1aaf2ab205be20846) - **feat:** add `ndarray/base/clip-index` [(#14432)](https://github.com/stdlib-js/stdlib/pull/14432) _(by Muhammad Haris, Athan Reines)_
-   [`dcb03da`](https://github.com/stdlib-js/stdlib/commit/dcb03da17f986abc96d0c3c913de9b602b5277a6) - **chore:** clean-up [(#14380)](https://github.com/stdlib-js/stdlib/pull/14380) _(by Philipp Burckhardt, Athan Reines)_
-   [`303b85c`](https://github.com/stdlib-js/stdlib/commit/303b85cb9b358b43a2f69e537f5dbaeebdad89a7) - **feat:** update `ndarray/base` TypeScript declarations [(#14366)](https://github.com/stdlib-js/stdlib/pull/14366) _(by stdlib-bot)_
-   [`6790020`](https://github.com/stdlib-js/stdlib/commit/67900203225ffd37694d4f7ce386988cd99482e3) - **docs:** update namespace table of contents [(#14367)](https://github.com/stdlib-js/stdlib/pull/14367) _(by stdlib-bot)_
-   [`2359f61`](https://github.com/stdlib-js/stdlib/commit/2359f618e3d65ff3c006f90e58f44b397c96b3e1) - **feat:** add `ndarray/base/kernels/generic/unary-strided1d/unblocked` _(by Athan Reines)_
-   [`0a1ac14`](https://github.com/stdlib-js/stdlib/commit/0a1ac149bcab7145a35d961a27e33fa0ba601182) - **docs:** fix descriptions and update spellings _(by Athan Reines)_
-   [`4e39b10`](https://github.com/stdlib-js/stdlib/commit/4e39b1060314ca789683f8dda79610d714f4d5e7) - **docs:** update spelling _(by Athan Reines)_
-   [`eb27106`](https://github.com/stdlib-js/stdlib/commit/eb271061b568c3f49f2f9b05e41786e3fa20063f) - **docs:** update description _(by Athan Reines)_
-   [`648628d`](https://github.com/stdlib-js/stdlib/commit/648628d7d9d28a3ef21c0dbbfda123b4c440eb50) - **docs:** update descriptions _(by Athan Reines)_
-   [`86774c6`](https://github.com/stdlib-js/stdlib/commit/86774c66302ff35ffec5222e60ac6f6606f261a8) - **docs:** update descriptions _(by Athan Reines)_
-   [`600c7a9`](https://github.com/stdlib-js/stdlib/commit/600c7a9e0f1864f33e9c645a434664513fc2e8b1) - **docs:** update types _(by Athan Reines)_
-   [`315c552`](https://github.com/stdlib-js/stdlib/commit/315c55284242de757dcb04684708f808cadcbb03) - **docs:** update examples _(by Athan Reines)_
-   [`fb041a6`](https://github.com/stdlib-js/stdlib/commit/fb041a68a9bcc18b7078e26ea11118d5459c2b3c) - **feat:** add `ndarray/base/kernels/generic/unary-strided1d/strategy` _(by Athan Reines)_
-   [`6ba7e59`](https://github.com/stdlib-js/stdlib/commit/6ba7e5910d85debbb0dd39ea8cfdaf8c458ffe4d) - **fix:** address off-by-one bug [(#14352)](https://github.com/stdlib-js/stdlib/pull/14352) _(by Philipp Burckhardt)_
-   [`0f459b6`](https://github.com/stdlib-js/stdlib/commit/0f459b6e5188aee3701259e63d793bef371ab41c) - **feat:** add `ndarray/base/kernels/generic/unary-strided1d/blocked` _(by Athan Reines)_
-   [`0a69d61`](https://github.com/stdlib-js/stdlib/commit/0a69d61b9e81475ea3d73179b78b35859a29a148) - **feat:** add `ndarray/base/kernels/utils/increment-offsets` _(by Athan Reines)_
-   [`cd45739`](https://github.com/stdlib-js/stdlib/commit/cd45739c455fc0c5e57b4a6a123b0ac8fd210b9d) - **docs:** fix comment _(by Athan Reines)_
-   [`c80658c`](https://github.com/stdlib-js/stdlib/commit/c80658c5375d12779a4ea876d58db0a11abf01da) - **feat:** add `setDescriptorOffsets` to namespace _(by Athan Reines)_
-   [`e420c9c`](https://github.com/stdlib-js/stdlib/commit/e420c9c71f8d4822a89f16c585b7d00a25d40d13) - **feat:** add `ndarray/base/set-descriptor-offsets` _(by Athan Reines)_
-   [`1571f8f`](https://github.com/stdlib-js/stdlib/commit/1571f8fdad36c00de4ec91ea1a52592e6bf0e2d1) - **test:** fix test case _(by Athan Reines)_
-   [`1744509`](https://github.com/stdlib-js/stdlib/commit/17445098977cca97af3b16c624f8cd0b739b1b80) - **bench:** update descriptions _(by Athan Reines)_
-   [`9890d24`](https://github.com/stdlib-js/stdlib/commit/9890d24b3b2c313681dd48f721d67e8f820103db) - **feat:** add `offsets` to namespace _(by Athan Reines)_
-   [`4bcb096`](https://github.com/stdlib-js/stdlib/commit/4bcb096c8138f5a9b8b53fcfec710f96809886fc) - **feat:** add `ndarray/base/offsets` _(by Athan Reines)_
-   [`4298108`](https://github.com/stdlib-js/stdlib/commit/429810892447fdffb2527cc5f1d9810c14f89a90) - **bench:** allow support for measuring different dtypes _(by Athan Reines)_
-   [`1394f07`](https://github.com/stdlib-js/stdlib/commit/1394f07f4be0e9678ac91838e7327ea19f25c629) - **refactor:** add support for ancillary ndarray arguments having trailing dimensions [(#14217)](https://github.com/stdlib-js/stdlib/pull/14217) _(by Muhammad Haris)_
-   [`a0ddbae`](https://github.com/stdlib-js/stdlib/commit/a0ddbae6d3f4bb2b9f95ff2e249202a5d3c95e82) - **docs:** fix description and add missing spaces [(#14202)](https://github.com/stdlib-js/stdlib/pull/14202) _(by Philipp Burckhardt)_
-   [`c496831`](https://github.com/stdlib-js/stdlib/commit/c496831f64a94cb4a710f24fafd15e468f6ba8f5) - **docs:** update examples [(#14187)](https://github.com/stdlib-js/stdlib/pull/14187) _(by stdlib-bot)_
-   [`29ec5d9`](https://github.com/stdlib-js/stdlib/commit/29ec5d9165c51810c9184116873893c8356cedfe) - **docs:** improve doctests for ndarray instances in `ndarray/every` [(#14179)](https://github.com/stdlib-js/stdlib/pull/14179) _(by Aryan Sharma)_
-   [`40156b8`](https://github.com/stdlib-js/stdlib/commit/40156b8c1f21cea5031108711ab00dfcaee4508c) - **docs:** update related packages sections [(#14038)](https://github.com/stdlib-js/stdlib/pull/14038) _(by stdlib-bot)_
-   [`f19d370`](https://github.com/stdlib-js/stdlib/commit/f19d370e0a194ac8ffed4916f8b8b51ecfe5896f) - **chore:** clean-up [(#14016)](https://github.com/stdlib-js/stdlib/pull/14016) _(by Philipp Burckhardt)_
-   [`58556f4`](https://github.com/stdlib-js/stdlib/commit/58556f408eedf1737bc4795fb2734ef4dd2a6b32) - **chore:** clean-up [(#13978)](https://github.com/stdlib-js/stdlib/pull/13978) _(by Philipp Burckhardt)_
-   [`ed2034b`](https://github.com/stdlib-js/stdlib/commit/ed2034b50d57287741f2492ce90c5a2fdd4434d2) - **chore:** fix C lint errors [(#13964)](https://github.com/stdlib-js/stdlib/pull/13964) _(by Ashutosh Choubey, Athan Reines)_
-   [`8ef56c4`](https://github.com/stdlib-js/stdlib/commit/8ef56c412bf46e234fdff7db65f6e489c406566b) - **refactor:** add `const` qualifiers _(by Athan Reines)_
-   [`7ae11bc`](https://github.com/stdlib-js/stdlib/commit/7ae11bca9e05607a14425d165dfed57584b880b8) - **chore:** clean-up [(#13834)](https://github.com/stdlib-js/stdlib/pull/13834) _(by Philipp Burckhardt)_
-   [`92c748d`](https://github.com/stdlib-js/stdlib/commit/92c748dac8ce3ad80070d5999c579a176348ea02) - **chore:** clean-up [(#13603)](https://github.com/stdlib-js/stdlib/pull/13603) _(by Philipp Burckhardt)_
-   [`b953edd`](https://github.com/stdlib-js/stdlib/commit/b953edd95d0ca1b521d0abbd2c2719d099ff7807) - **refactor:** use `constants/float64/nan` and clean-up [(#13585)](https://github.com/stdlib-js/stdlib/pull/13585) _(by Philipp Burckhardt)_
-   [`b2b099d`](https://github.com/stdlib-js/stdlib/commit/b2b099d42101650779830516980e8e6188bf6bfb) - **fix:** avoid block iteration when needing strict traversal order _(by Athan Reines)_
-   [`be96f28`](https://github.com/stdlib-js/stdlib/commit/be96f28fa80edb1ea8d516053fbab3d01893bc66) - **fix:** avoid block iteration when needing strict traversal order _(by Athan Reines)_
-   [`b18a134`](https://github.com/stdlib-js/stdlib/commit/b18a134a47895fc3e56018929222d356d3ef10c2) - **docs:** update related packages sections [(#13397)](https://github.com/stdlib-js/stdlib/pull/13397) _(by stdlib-bot)_
-   [`d32732a`](https://github.com/stdlib-js/stdlib/commit/d32732aad13ce518c74ce6c7ec1982d7b994e071) - **bench:** fix assertion [(#13391)](https://github.com/stdlib-js/stdlib/pull/13391) _(by Philipp Burckhardt, Athan Reines)_
-   [`945328a`](https://github.com/stdlib-js/stdlib/commit/945328aa14e710f4b828b8fa303173c660c77817) - **chore:** clean-up [(#13390)](https://github.com/stdlib-js/stdlib/pull/13390) _(by Philipp Burckhardt)_
-   [`f449b5c`](https://github.com/stdlib-js/stdlib/commit/f449b5c1784f60ab3322393dc3e51ad497ce12d2) - **docs:** update related packages sections [(#13381)](https://github.com/stdlib-js/stdlib/pull/13381) _(by stdlib-bot)_
-   [`e8b3a87`](https://github.com/stdlib-js/stdlib/commit/e8b3a879b467bf7a10632d4951c58048c8bd0fa1) - **docs:** update related packages sections [(#13345)](https://github.com/stdlib-js/stdlib/pull/13345) _(by stdlib-bot)_
-   [`bce3f55`](https://github.com/stdlib-js/stdlib/commit/bce3f55d4c882af77d2401d8622d818369421c39) - **docs:** update related packages sections [(#13313)](https://github.com/stdlib-js/stdlib/pull/13313) _(by stdlib-bot)_
-   [`a12fce1`](https://github.com/stdlib-js/stdlib/commit/a12fce1cd6bd65c7aee8a2aee997200f71c83a62) - **docs:** update related packages sections [(#13276)](https://github.com/stdlib-js/stdlib/pull/13276) _(by stdlib-bot)_
-   [`35b0ceb`](https://github.com/stdlib-js/stdlib/commit/35b0cebbcc09fbd8360368d789baf52331ff02c5) - **chore:** fix EditorConfig lint errors [(#13240)](https://github.com/stdlib-js/stdlib/pull/13240) _(by Ujjwal Verma)_
-   [`e9f7554`](https://github.com/stdlib-js/stdlib/commit/e9f75542701aa7535be20b624f35a483b4c6e34d) - **docs:** update related packages sections [(#13187)](https://github.com/stdlib-js/stdlib/pull/13187) _(by stdlib-bot)_
-   [`4b16c6e`](https://github.com/stdlib-js/stdlib/commit/4b16c6ed254600362147eb47602af2687ac97814) - **feat:** update `ndarray/matrix` TypeScript declarations [(#13160)](https://github.com/stdlib-js/stdlib/pull/13160) _(by stdlib-bot)_
-   [`1428ba4`](https://github.com/stdlib-js/stdlib/commit/1428ba4e084c92135e0fe4d2568e7180de91731e) - **docs:** update related packages sections [(#13158)](https://github.com/stdlib-js/stdlib/pull/13158) _(by stdlib-bot)_
-   [`a89402a`](https://github.com/stdlib-js/stdlib/commit/a89402ae3d59a3c0d1e6d7bc735dd8804ef6b048) - **docs:** update namespace table of contents [(#13161)](https://github.com/stdlib-js/stdlib/pull/13161) _(by stdlib-bot, Philipp Burckhardt)_
-   [`7dc9808`](https://github.com/stdlib-js/stdlib/commit/7dc98086e9503556dc548aa2e4899f299c12999f) - **docs:** fix examples, notes, and return description [(#13151)](https://github.com/stdlib-js/stdlib/pull/13151) _(by Philipp Burckhardt)_
-   [`d5f4058`](https://github.com/stdlib-js/stdlib/commit/d5f40586d65278965d4e3c98b774ca7505a92e0a) - **docs:** update option description [(#13145)](https://github.com/stdlib-js/stdlib/pull/13145) _(by stdlib-bot)_
-   [`7ff0456`](https://github.com/stdlib-js/stdlib/commit/7ff0456ac62f36e058b8f25bd3628750ab3daf7f) - **docs:** document accepted arguments _(by Athan Reines)_
-   [`56ffe96`](https://github.com/stdlib-js/stdlib/commit/56ffe96cd1f83bb3e66cc0c2b63eba05fd2d5ee9) - **docs:** document accepted arguments _(by Athan Reines)_
-   [`2e56dfa`](https://github.com/stdlib-js/stdlib/commit/2e56dfa5c8f48ea64c01692be8cc4ef5a7999d1e) - **feat:** add `Int32Matrix` to namespace _(by Athan Reines)_
-   [`03d3cb0`](https://github.com/stdlib-js/stdlib/commit/03d3cb0a816d66f3f6030b2264f839936877ab57) - **feat:** add `ndarray/matrix/int32` _(by Athan Reines)_
-   [`f5beb7b`](https://github.com/stdlib-js/stdlib/commit/f5beb7b7fcecce5c85c4f731e4df9eceb7c98578) - **feat:** add `Complex64Matrix` to namespace _(by Athan Reines)_
-   [`117fe75`](https://github.com/stdlib-js/stdlib/commit/117fe751816caf42111d31fa39b9fe2503ad6665) - **feat:** add `ndarray/matrix/complex64` _(by Athan Reines)_
-   [`938cdf3`](https://github.com/stdlib-js/stdlib/commit/938cdf3e67b39a60c4dbac0b59f4100489abbe74) - **feat:** add `Complex128Matrix` to namespace _(by Athan Reines)_
-   [`6e71938`](https://github.com/stdlib-js/stdlib/commit/6e719388f340e1b01f4831cc2d64d1d662ad32df) - **feat:** add `ndarray/matrix/complex128` _(by Athan Reines)_
-   [`f4b524c`](https://github.com/stdlib-js/stdlib/commit/f4b524c3b7329c10f3623aa534bbc36434342620) - **feat:** add `Float32Matrix` to namespace _(by Athan Reines)_
-   [`d26b827`](https://github.com/stdlib-js/stdlib/commit/d26b827c5b7d33b251406c853081eef1a43a3a26) - **docs:** update descriptions _(by Athan Reines)_
-   [`d93e3df`](https://github.com/stdlib-js/stdlib/commit/d93e3df2ee39745a4af0f9c7341c77446b43f220) - **feat:** add `ndarray/matrix/float32` _(by Athan Reines)_
-   [`31016c4`](https://github.com/stdlib-js/stdlib/commit/31016c40769d96ea8d60dc03967378373f12b997) - **feat:** add `Float64Matrix` to namespace _(by Athan Reines)_
-   [`af1484d`](https://github.com/stdlib-js/stdlib/commit/af1484d610d52886bd70176a603945b734480f7d) - **feat:** add `ndarray/matrix/float64` _(by Athan Reines)_
-   [`206c0f4`](https://github.com/stdlib-js/stdlib/commit/206c0f4cec52a225c042b7788aa97c4e631d09a3) - **docs:** update descriptions _(by Athan Reines)_
-   [`ae0704c`](https://github.com/stdlib-js/stdlib/commit/ae0704c8acf3023469ab02686154e26193a601cd) - **docs:** fix typo `PREMABLE` to `PREAMBLE` [(#13130)](https://github.com/stdlib-js/stdlib/pull/13130) _(by anee3)_
-   [`3adbe8a`](https://github.com/stdlib-js/stdlib/commit/3adbe8a17ba4a8ac59a6dbb66085ee84cb78d35d) - **docs:** propagate fixes to sibling packages [(#13133)](https://github.com/stdlib-js/stdlib/pull/13133) _(by Philipp Burckhardt)_
-   [`92b5eb4`](https://github.com/stdlib-js/stdlib/commit/92b5eb479a9ba6d3fe4f722d2f1b47e61a03122c) - **fix:** use correct argument during error message interpolation and update descriptions [(#13105)](https://github.com/stdlib-js/stdlib/pull/13105) _(by Philipp Burckhardt)_
-   [`1977f92`](https://github.com/stdlib-js/stdlib/commit/1977f92944b56c40c27b23d74570f2958adc7a39) - **docs:** update documented default value for `submode` option [(#13106)](https://github.com/stdlib-js/stdlib/pull/13106) _(by Philipp Burckhardt)_
-   [`e6cc42b`](https://github.com/stdlib-js/stdlib/commit/e6cc42bab0268753252236d0e7511c97443754cc) - **fix:** correct typo in enum name and fix C examples [(#13088)](https://github.com/stdlib-js/stdlib/pull/13088) _(by anee3)_
-   [`9e91810`](https://github.com/stdlib-js/stdlib/commit/9e91810bfa37f32b66e04ac1ee69b640ea2e43ff) - **feat:** update `ndarray/base/assert` TypeScript declarations [(#13119)](https://github.com/stdlib-js/stdlib/pull/13119) _(by stdlib-bot)_
-   [`839aaf6`](https://github.com/stdlib-js/stdlib/commit/839aaf681cf5e10b2f4d1ed566d716dd2726421b) - **docs:** update documentation [(#13120)](https://github.com/stdlib-js/stdlib/pull/13120) _(by stdlib-bot)_
-   [`4a14673`](https://github.com/stdlib-js/stdlib/commit/4a1467352fcbd486caca6564a300c627449d796d) - **docs:** update namespace table of contents [(#13121)](https://github.com/stdlib-js/stdlib/pull/13121) _(by stdlib-bot)_
-   [`8bf9161`](https://github.com/stdlib-js/stdlib/commit/8bf91614301abf9249ff3ea9379baa4bc6c450e0) - **feat:** add `ndarray/matrix` namespace _(by Athan Reines)_
-   [`dc9a2a7`](https://github.com/stdlib-js/stdlib/commit/dc9a2a7eb4962f9743ba7a7369a6593669370296) - **feat:** add `ndarray/matrix/ctor` _(by Athan Reines)_
-   [`29b2bde`](https://github.com/stdlib-js/stdlib/commit/29b2bded9ac858b970a2866f20000ae39681e602) - **bench:** measure a subset of dtypes _(by Athan Reines)_
-   [`585603b`](https://github.com/stdlib-js/stdlib/commit/585603b45bb17f82056940bd0cf3dca981a20fbb) - **feat:** add support for `Float16Array` _(by Athan Reines)_
-   [`f021c70`](https://github.com/stdlib-js/stdlib/commit/f021c7064415469b10f226ff7a9bd612786d8eff) - **docs:** update notes _(by Athan Reines)_
-   [`7a4fa8e`](https://github.com/stdlib-js/stdlib/commit/7a4fa8e8e7031325ae3efdcd6f4d1f427bf1df6b) - **docs:** add notes _(by Athan Reines)_
-   [`c148ba7`](https://github.com/stdlib-js/stdlib/commit/c148ba73d3d68a71a4b1dc5b358030459fe9388b) - **refactor:** use assertion utilities and add FIXME _(by Athan Reines)_
-   [`c68f1d9`](https://github.com/stdlib-js/stdlib/commit/c68f1d9fca11a9040ecc51e1c1d05ffa11da3b61) - **docs:** fix default option value _(by Athan Reines)_
-   [`c9a4e5c`](https://github.com/stdlib-js/stdlib/commit/c9a4e5ce4cfa693bb66df02c8182e003a88f9b20) - **feat:** add `isGenericDataType` _(by Athan Reines)_
-   [`d4323d4`](https://github.com/stdlib-js/stdlib/commit/d4323d42b1e6509b6fc8fd2cbb44117f1011b1aa) - **feat:** add `ndarray/base/assert/is-generic-data-type` _(by Athan Reines)_
-   [`34da35d`](https://github.com/stdlib-js/stdlib/commit/34da35d9674e4dcf02465949fd39eaf4b3a342e3) - **feat:** add `isBinaryDataType` to namespace _(by Athan Reines)_
-   [`3b85408`](https://github.com/stdlib-js/stdlib/commit/3b85408231a00d40ac90c05c971ce83576e65ba0) - **feat:** add `ndarray/base/assert/is-binary-data-type` _(by Athan Reines)_
-   [`efdecd0`](https://github.com/stdlib-js/stdlib/commit/efdecd0ca3e6e8a31c0dfe5ee18a91b6d64abd73) - **refactor:** use base array utilities _(by Athan Reines)_
-   [`4b3d572`](https://github.com/stdlib-js/stdlib/commit/4b3d572dc99bb18ada036a472deca6c0429d9dfb) - **docs:** update example [(#13061)](https://github.com/stdlib-js/stdlib/pull/13061) _(by Philipp Burckhardt, Athan Reines)_
-   [`953b185`](https://github.com/stdlib-js/stdlib/commit/953b185c676ade1db334df956325b67006b2a996) - **docs:** fix example _(by Athan Reines)_
-   [`a0740ff`](https://github.com/stdlib-js/stdlib/commit/a0740ff717285ec77bca66efa3133061321184e3) - **docs:** update related packages sections [(#13007)](https://github.com/stdlib-js/stdlib/pull/13007) _(by stdlib-bot)_
-   [`dbe4c82`](https://github.com/stdlib-js/stdlib/commit/dbe4c820ea98330253b4054a5bc9b04b2293415b) - **docs:** propagate fixes to sibling packages [(#12677)](https://github.com/stdlib-js/stdlib/pull/12677) _(by Philipp Burckhardt, Athan Reines)_
-   [`c698eb1`](https://github.com/stdlib-js/stdlib/commit/c698eb1e0c90cd6ecdd9eb529c5805c66bcac2a8) - **chore:** update keywords [(#12757)](https://github.com/stdlib-js/stdlib/pull/12757) _(by Philipp Burckhardt)_
-   [`f0b0127`](https://github.com/stdlib-js/stdlib/commit/f0b0127cb1f7a47157f768981bac2e87463f2efa) - **docs:** update related packages sections [(#12913)](https://github.com/stdlib-js/stdlib/pull/12913) _(by stdlib-bot)_
-   [`aedcf13`](https://github.com/stdlib-js/stdlib/commit/aedcf1310cfe8c323ca03bf52d5f27021f5b8927) - **fix:** wrap `RangeError` messages with `format` [(#12912)](https://github.com/stdlib-js/stdlib/pull/12912) _(by Philipp Burckhardt, Athan Reines)_
-   [`0293981`](https://github.com/stdlib-js/stdlib/commit/0293981bc2e4dcdf3ec3f570c9326c049fe40b2c) - **docs:** replace \"array\" with \"ndarray\" in various type declarations [(#12828)](https://github.com/stdlib-js/stdlib/pull/12828) _(by Philipp Burckhardt)_
-   [`43fb779`](https://github.com/stdlib-js/stdlib/commit/43fb7797d582eea6ad549cc82e0c89848c2ee4f9) - **chore:** remove stray file [(#12820)](https://github.com/stdlib-js/stdlib/pull/12820) _(by Philipp Burckhardt)_
-   [`6a027a4`](https://github.com/stdlib-js/stdlib/commit/6a027a42f2488d90e0a0c6873735397a26cdf5c4) - **docs:** update `ndarray/base` TypeScript declarations [(#12834)](https://github.com/stdlib-js/stdlib/pull/12834) _(by stdlib-bot)_
-   [`4b35470`](https://github.com/stdlib-js/stdlib/commit/4b35470b5d827db631a59fba4f848aba4a44110c) - **docs:** update related packages sections [(#12823)](https://github.com/stdlib-js/stdlib/pull/12823) _(by stdlib-bot)_
-   [`cae5335`](https://github.com/stdlib-js/stdlib/commit/cae53357950b4c389b0020878c268995cd79d222) - **docs:** propagate develop fixes to sibling packages [(#12736)](https://github.com/stdlib-js/stdlib/pull/12736) _(by Philipp Burckhardt)_
-   [`8477cf4`](https://github.com/stdlib-js/stdlib/commit/8477cf466ddfda9e00d3cf246d16f1bc8499943c) - **docs:** fix descriptions in `ndarray/base/nulls-like` [(#12756)](https://github.com/stdlib-js/stdlib/pull/12756) _(by Philipp Burckhardt)_
-   [`4b1307f`](https://github.com/stdlib-js/stdlib/commit/4b1307f5f7a8e2d718f067772534505ca27aa0da) - **docs:** update `ndarray` TypeScript declarations [(#12746)](https://github.com/stdlib-js/stdlib/pull/12746) _(by stdlib-bot)_
-   [`de39564`](https://github.com/stdlib-js/stdlib/commit/de395643f761c77298491ab507475a32ab8402e9) - **docs:** update related packages sections [(#12743)](https://github.com/stdlib-js/stdlib/pull/12743) _(by stdlib-bot)_
-   [`098451f`](https://github.com/stdlib-js/stdlib/commit/098451fcfd33729cc05260ae5c74113819741f80) - **fix:** widen `mode` option type in `ndarray/sub2ind` to accept a single mode [(#12628)](https://github.com/stdlib-js/stdlib/pull/12628) _(by Philipp Burckhardt, Athan Reines)_
-   [`b696736`](https://github.com/stdlib-js/stdlib/commit/b696736186a5c6acce24c49f6b613832941c0cf1) - **fix:** bind generic type parameter to input ndarray in `ndarray/with` [(#12626)](https://github.com/stdlib-js/stdlib/pull/12626) _(by Philipp Burckhardt)_
-   [`a2a20a2`](https://github.com/stdlib-js/stdlib/commit/a2a20a2a6731a73a6e58cdf84d4e527ae939799e) - **fix:** infer input ndarray type in `ndarray/some-by` assign overloads [(#12627)](https://github.com/stdlib-js/stdlib/pull/12627) _(by Philipp Burckhardt)_
-   [`a7e07a6`](https://github.com/stdlib-js/stdlib/commit/a7e07a6f17f0974dca43b7bdc0245ce71c28ec86) - **docs:** update namespace table of contents [(#12690)](https://github.com/stdlib-js/stdlib/pull/12690) _(by stdlib-bot)_
-   [`e98a2a0`](https://github.com/stdlib-js/stdlib/commit/e98a2a0ffd29fe7da7a95ac18b4a1e519464fde0) - **feat:** update `ndarray/base` TypeScript declarations [(#12688)](https://github.com/stdlib-js/stdlib/pull/12688) _(by stdlib-bot)_
-   [`8060cfe`](https://github.com/stdlib-js/stdlib/commit/8060cfed800ae155e24fd1298e1a6c7462dcc3ec) - **docs:** update `ndarray` TypeScript declarations [(#12689)](https://github.com/stdlib-js/stdlib/pull/12689) _(by stdlib-bot)_
-   [`c016f87`](https://github.com/stdlib-js/stdlib/commit/c016f877831218b06cb925732a4f33612b58d5f8) - **feat:** add `assignDiagonal` to namespace _(by Athan Reines)_
-   [`b186702`](https://github.com/stdlib-js/stdlib/commit/b186702222b3b2cd2039d886b62ce78bd2f6af3b) - **feat:** add `ndarray/base/assign-diagonal` [(#11993)](https://github.com/stdlib-js/stdlib/pull/11993) _(by Muhammad Haris, Athan Reines)_
-   [`07a3349`](https://github.com/stdlib-js/stdlib/commit/07a3349f6ab025490bafad9cd3b2d08df70f1fed) - **fix:** use correct export names [(#12665)](https://github.com/stdlib-js/stdlib/pull/12665) _(by Philipp Burckhardt, Athan Reines)_
-   [`104ec96`](https://github.com/stdlib-js/stdlib/commit/104ec966cbe5e4530a183aed20422da4b129ac6e) - **refactor:** align parameter names in `ndarray/base/nullary-loop-interchange-order` [(#12668)](https://github.com/stdlib-js/stdlib/pull/12668) _(by Philipp Burckhardt)_
-   [`a9e03ed`](https://github.com/stdlib-js/stdlib/commit/a9e03edc48bf43a1c290ed1ec1e2f69186678b15) - **refactor:** add missing generic type-parameter defaults in `ndarray` reverse declarations [(#12666)](https://github.com/stdlib-js/stdlib/pull/12666) _(by Philipp Burckhardt)_
-   [`d01cc15`](https://github.com/stdlib-js/stdlib/commit/d01cc150c5d271c5132af9706f86fd15160e5f39) - **docs:** update `ndarray` TypeScript declarations [(#12662)](https://github.com/stdlib-js/stdlib/pull/12662) _(by stdlib-bot)_
-   [`69a4924`](https://github.com/stdlib-js/stdlib/commit/69a49243032c5e1a845cba2f895c835a49368b77) - **docs:** update `ndarray/iter` TypeScript declarations [(#12661)](https://github.com/stdlib-js/stdlib/pull/12661) _(by stdlib-bot)_
-   [`02ceb9e`](https://github.com/stdlib-js/stdlib/commit/02ceb9ef7c4b0b987a79f07daa750ea9c18f3159) - **docs:** update `ndarray/base` TypeScript declarations [(#12660)](https://github.com/stdlib-js/stdlib/pull/12660) _(by stdlib-bot)_
-   [`cd863cf`](https://github.com/stdlib-js/stdlib/commit/cd863cfcc93259fc77714263c6c8b532c84563a3) - **docs:** propagate recent develop fixes to sibling packages [(#12642)](https://github.com/stdlib-js/stdlib/pull/12642) _(by Philipp Burckhardt)_
-   [`4e89875`](https://github.com/stdlib-js/stdlib/commit/4e898755cf98f6e3b8d8c24079fb9ea7730f2d9c) - **fix:** preserve input ndarray type in `ndarray/base/maybe-broadcast-array-except-dimensions` [(#12629)](https://github.com/stdlib-js/stdlib/pull/12629) _(by Philipp Burckhardt, Athan Reines)_
-   [`95016b8`](https://github.com/stdlib-js/stdlib/commit/95016b8c7179f978fb8ef5b272cff36b523e06e6) - **fix:** add missing import in `ndarray/base/unflatten` declarations [(#12625)](https://github.com/stdlib-js/stdlib/pull/12625) _(by Philipp Burckhardt, Athan Reines)_
-   [`3116666`](https://github.com/stdlib-js/stdlib/commit/3116666b3e530b2e6fb161924ae4c43cdf02905b) - **docs:** correct TSDoc across `ndarray` TypeScript declarations [(#12635)](https://github.com/stdlib-js/stdlib/pull/12635) _(by Philipp Burckhardt, Athan Reines)_
-   [`727a69c`](https://github.com/stdlib-js/stdlib/commit/727a69cb34991e322acd1fc76c828a7243faf96f) - **refactor:** remove redundant overload in `ndarray/base/transpose` [(#12632)](https://github.com/stdlib-js/stdlib/pull/12632) _(by Philipp Burckhardt)_
-   [`853c4b4`](https://github.com/stdlib-js/stdlib/commit/853c4b4f23a7187a6acaf937d9f7af2f079e941d) - **refactor:** remove redundant union member in `ndarray/base/some` [(#12634)](https://github.com/stdlib-js/stdlib/pull/12634) _(by Philipp Burckhardt)_
-   [`81bb9b4`](https://github.com/stdlib-js/stdlib/commit/81bb9b4388146ac422e75697d177c2beeaf47d41) - **docs:** update `ndarray/iter` TypeScript declarations [(#12592)](https://github.com/stdlib-js/stdlib/pull/12592) _(by stdlib-bot)_
-   [`e08276d`](https://github.com/stdlib-js/stdlib/commit/e08276d789ba1671769175bf5d2c3c5f587f6dca) - **feat:** update `ndarray` TypeScript declarations [(#12593)](https://github.com/stdlib-js/stdlib/pull/12593) _(by stdlib-bot)_
-   [`4c3829b`](https://github.com/stdlib-js/stdlib/commit/4c3829b6cd5973e47ffe7c3b5a88ed1bfb7c63f6) - **chore:** propagate recent develop fixes to sibling packages [(#12558)](https://github.com/stdlib-js/stdlib/pull/12558) _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 38 people contributed to this release. Thank you to the following contributors:

-   Abhay Siri A M
-   Abhist
-   Adarsh Mishra
-   Aditya Kumar
-   Anshu Raj Bisoyi
-   Aryan Sachin
-   Aryan Sharma
-   Ashutosh Choubey
-   Athan Reines
-   Deepak Meena
-   Divyanshu
-   Georgefifth
-   JoyBoy
-   Junaid Momin
-   Kanika Sharma
-   Kartik
-   Kaustubh Patange
-   Madhav Sai
-   Meet Ramjiyani
-   Muhammad Haris
-   Mustansir-06
-   Philipp Burckhardt
-   Prashant Kumar Yadav
-   Ronit Sawaiyan
-   Samarth Kolarkar
-   Subhankar satpathy
-   Tanu Saini
-   UJJWAL RAJ
-   Uday Gund
-   Ujjwal Verma
-   Utsav
-   Yashvardhan Thanvi
-   Yug Bhatia
-   anee3
-   harshitazzz
-   naman goyal
-   navenavelimargam
-   raus7n

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.4.1">

## 0.4.1 (2026-06-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.4.0">

## 0.4.0 (2026-06-05)

<section class="features">

### Features

-   [`03150a9`](https://github.com/stdlib-js/stdlib/commit/03150a9b33931a90b5e1b374f8a7c511baeaa2cb) - update `ndarray/base` TypeScript declarations [(#12259)](https://github.com/stdlib-js/stdlib/pull/12259)
-   [`71da5f4`](https://github.com/stdlib-js/stdlib/commit/71da5f45e9be4fc41109a09df18b0ae4aadd0a4b) - add `ndarraylike2descriptor` to namespace
-   [`cba1074`](https://github.com/stdlib-js/stdlib/commit/cba107442ad2820bdb3d7abe470e5a6bf4398442) - add `ndarray/base/ndarraylike2descriptor`
-   [`558288c`](https://github.com/stdlib-js/stdlib/commit/558288c022c1a3612cb5924f1383d0c9d831ebbc) - add `truesLike` to namespace
-   [`17ab77f`](https://github.com/stdlib-js/stdlib/commit/17ab77f62dbb21592e3a8a856fada9ec08dce0d8) - add `ndarray/trues-like`
-   [`598f6bd`](https://github.com/stdlib-js/stdlib/commit/598f6bda7563b2cb2a656dbd27ae1437c13a6091) - add `falsesLike` to namespace
-   [`51957bb`](https://github.com/stdlib-js/stdlib/commit/51957bb310d8dfb72455771eb669683f499ba9a0) - add `ndarray/falses-like`
-   [`ef0c0ee`](https://github.com/stdlib-js/stdlib/commit/ef0c0ee0ca07b8e80443503eec824cb98a0f32fc) - add `trues` to namespace
-   [`afa41ed`](https://github.com/stdlib-js/stdlib/commit/afa41ed81e1f3a3d96baa463ad0df681b96490c3) - add `ndarray/trues`
-   [`3a2c420`](https://github.com/stdlib-js/stdlib/commit/3a2c4202494b17834a1d35227a9d79aa7339cac1) - add `falses` to namespace
-   [`fad2314`](https://github.com/stdlib-js/stdlib/commit/fad2314e74226b9cfc8c983a83cfd32a68360a56) - add `ndarray/falses`
-   [`043d7df`](https://github.com/stdlib-js/stdlib/commit/043d7df01c4423ca2ef6b80f1003df5049f98296) - add `truesLike` to namespace
-   [`2e5a8c9`](https://github.com/stdlib-js/stdlib/commit/2e5a8c97037ab5c11bcddca57bb986994f9d5561) - add `ndarray/base/trues-like`
-   [`ff61c1a`](https://github.com/stdlib-js/stdlib/commit/ff61c1a0ff66321e8755b17eb152c86dc79ba18d) - add `falsesLike` to namespace
-   [`2dcfa84`](https://github.com/stdlib-js/stdlib/commit/2dcfa84001f8b3a2193c369a92000aea562ff861) - add `ndarray/base/falses-like`
-   [`138ca61`](https://github.com/stdlib-js/stdlib/commit/138ca61525f3b313a3bb20ae7967672360ec4623) - add `nullsLike` to namespace
-   [`be92fbb`](https://github.com/stdlib-js/stdlib/commit/be92fbbaf3cb95168421db5caa204e2427194671) - add `ndarray/base/nulls-like`
-   [`4c997ac`](https://github.com/stdlib-js/stdlib/commit/4c997accfed0300c421104372e2621ec943c6ecf) - add `nans` to namespace
-   [`360877d`](https://github.com/stdlib-js/stdlib/commit/360877d131df2be59d1c0e4bf77928309519a341) - add `ndarray/nans`
-   [`3cefb9e`](https://github.com/stdlib-js/stdlib/commit/3cefb9eb9d4d70f52f80274ddd57a17c707c06d6) - add `nansLike` to namespace
-   [`17d522f`](https://github.com/stdlib-js/stdlib/commit/17d522f0eb85a41c1e5e265fdab34cc4b4aa8ffd) - add `ndarray/base/nans-like`
-   [`2c835da`](https://github.com/stdlib-js/stdlib/commit/2c835dabc4f37afb4f855dec66742d50d14adf32) - add `nansLike` to namespace
-   [`b9ecb29`](https://github.com/stdlib-js/stdlib/commit/b9ecb2970eedca271688dc7fc12ee2247a43cbf3) - add `ndarray/nans-like`
-   [`0d5b82a`](https://github.com/stdlib-js/stdlib/commit/0d5b82a1055d8a5fe51eae4011bedf64844fb48e) - add `onesLike` to namespace
-   [`64a9fda`](https://github.com/stdlib-js/stdlib/commit/64a9fda26a1e5411a439fbcff6b567e7ed1ea6b7) - add `ndarray/ones-like`
-   [`e38bbc8`](https://github.com/stdlib-js/stdlib/commit/e38bbc844b58b38ccb22be0ee62b0a42aa90fd75) - add `transpose` and `toTransposed` to namespace
-   [`c541417`](https://github.com/stdlib-js/stdlib/commit/c5414171e07489c15e73b63e8ae437a24118a1f0) - add `ndarray/to-transposed` [(#12031)](https://github.com/stdlib-js/stdlib/pull/12031)
-   [`5c1463c`](https://github.com/stdlib-js/stdlib/commit/5c1463c8c0240b44991231d5b8b120d78c6d8ad1) - add `ndarray/transpose` [(#12030)](https://github.com/stdlib-js/stdlib/pull/12030)
-   [`0e2b5a5`](https://github.com/stdlib-js/stdlib/commit/0e2b5a5e9dec8520a7e6676876aae915c4b2ab2c) - add `descriptor` to namespace
-   [`b5d65f3`](https://github.com/stdlib-js/stdlib/commit/b5d65f3863b2d9bcee6f6dbfc53fff58a10380d4) - add `ndarray/base/descriptor`
-   [`851962b`](https://github.com/stdlib-js/stdlib/commit/851962b6ea17e9ac3d0ab09617432121e007a0ed) - add `toReversedDimensions` to namespace
-   [`b6e7646`](https://github.com/stdlib-js/stdlib/commit/b6e764678401a9a7eb387c0b84f2929299108bab) - add `ndarray/to-reversed-dimensions` [(#11981)](https://github.com/stdlib-js/stdlib/pull/11981)
-   [`e0a3342`](https://github.com/stdlib-js/stdlib/commit/e0a33421dde2803276ad95491519f8839415d93c) - add `outputOrder` to namespace
-   [`52bc84e`](https://github.com/stdlib-js/stdlib/commit/52bc84e510174894e39456fc301d1f9045ae444b) - add `ndarray/base/output-order`
-   [`fbcdce5`](https://github.com/stdlib-js/stdlib/commit/fbcdce5ba59c49bfc26be799ef03371e8294813a) - add `consensusOrder` to namespace
-   [`b3ec3d3`](https://github.com/stdlib-js/stdlib/commit/b3ec3d3993be5ae78e6da79502d2cabc9eadb2ad) - add `ndarray/base/consensus-order`
-   [`8ac6900`](https://github.com/stdlib-js/stdlib/commit/8ac69007fbf762b73830254f94edf16ce16799c7) - add `toReversedDimensions` to namespace
-   [`03405cc`](https://github.com/stdlib-js/stdlib/commit/03405cc777f8b9ac92e9e3629bc58161b7f388ac) - add `ndarray/base/to-reversed-dimensions` [(#11955)](https://github.com/stdlib-js/stdlib/pull/11955)
-   [`c625170`](https://github.com/stdlib-js/stdlib/commit/c6251708ba16c75c5e7d98d245dc86d7738ebfc1) - add `first`, `diagonal`, `reverseDimensions`, and `toUnflattened` to namespace
-   [`f1cdb3d`](https://github.com/stdlib-js/stdlib/commit/f1cdb3dc2daa032c75f77b1960375452913a2d3f) - add `fillDiagonal` to namespace
-   [`0710070`](https://github.com/stdlib-js/stdlib/commit/07100701aa7412f1d9eba15ae62511f5a74616ea) - add `ndarray/base/fill-diagonal` [(#11913)](https://github.com/stdlib-js/stdlib/pull/11913)
-   [`36044b1`](https://github.com/stdlib-js/stdlib/commit/36044b17e4a5cfb74f46eb66e0b8767a86fa5d38) - add `ndarray/first` [(#11907)](https://github.com/stdlib-js/stdlib/pull/11907)
-   [`5192af7`](https://github.com/stdlib-js/stdlib/commit/5192af79ff02342bed92b48a084f18b9316099e8) - add `ndarray/to-unflattened` [(#11891)](https://github.com/stdlib-js/stdlib/pull/11891)
-   [`02b39b4`](https://github.com/stdlib-js/stdlib/commit/02b39b48e4de069af553e2e599292d3b815056fc) - add `ndarray/diagonal` [(#11900)](https://github.com/stdlib-js/stdlib/pull/11900)
-   [`60188d9`](https://github.com/stdlib-js/stdlib/commit/60188d95e63c0890f6d2a30e8a813518a2a00ad7) - add `ndarray/reverse-dimensions` [(#11910)](https://github.com/stdlib-js/stdlib/pull/11910)
-   [`186eaa3`](https://github.com/stdlib-js/stdlib/commit/186eaa37ff742abc21f39fa7517cb87304e88b9b) - add `last` to namespace
-   [`9e8bb89`](https://github.com/stdlib-js/stdlib/commit/9e8bb89bc03487354d9a6ed8eff2595c6239cb53) - add `ndarray/last` [(#11881)](https://github.com/stdlib-js/stdlib/pull/11881)
-   [`30a2cc1`](https://github.com/stdlib-js/stdlib/commit/30a2cc1a3fd972f532a853f5a94b68a5fb7e38df) - add `diagonal` and `reverseDimensions` to namespace
-   [`632bef3`](https://github.com/stdlib-js/stdlib/commit/632bef35c4b9d42d7707c1f4e6f0b3c9ed002144) - add `ndarray/base/diagonal` [(#11851)](https://github.com/stdlib-js/stdlib/pull/11851)
-   [`553d9b4`](https://github.com/stdlib-js/stdlib/commit/553d9b4650ce25ef26d7c6e54bbf715f76001cbe) - add `ndarray/base/reverse-dimensions` [(#9894)](https://github.com/stdlib-js/stdlib/pull/9894)
-   [`7c54f16`](https://github.com/stdlib-js/stdlib/commit/7c54f16e5ad8e3bb02fef147a07faf04e4d56e40) - add `toRot180` and `toRotl90` to namespace
-   [`e3a873f`](https://github.com/stdlib-js/stdlib/commit/e3a873f246d0b6e2291c6299c7abd82a1eab2399) - add `ndarray/to-rot180` [(#11848)](https://github.com/stdlib-js/stdlib/pull/11848)
-   [`6cda0c6`](https://github.com/stdlib-js/stdlib/commit/6cda0c6d97f586093ca32e101114c718eab9ea2f) - add `ndarray/to-rotl90` [(#11847)](https://github.com/stdlib-js/stdlib/pull/11847)
-   [`ba7a157`](https://github.com/stdlib-js/stdlib/commit/ba7a1573c32d5660eb775e6abc9e1edc74f418bf) - add `reinterpretComplex` to namespace
-   [`2eb9120`](https://github.com/stdlib-js/stdlib/commit/2eb91207923da61aeee4a77e5cf1d0f408e26715) - add `ndarray/base/reinterpret-complex` [(#11779)](https://github.com/stdlib-js/stdlib/pull/11779)
-   [`e7ca25d`](https://github.com/stdlib-js/stdlib/commit/e7ca25d57d77aa8c78ed1f848b3f8f90f48da393) - add `unflatten` and `ndarraylike2scalar` to namespace
-   [`b5a289b`](https://github.com/stdlib-js/stdlib/commit/b5a289be8b05adcf88b84be696e786859fe88316) - add `ndarray/unflatten` [(#11781)](https://github.com/stdlib-js/stdlib/pull/11781)
-   [`35051b4`](https://github.com/stdlib-js/stdlib/commit/35051b4cf2f746feafb3673af334b86215d239be) - add `ndarray/ndarraylike2scalar` [(#11780)](https://github.com/stdlib-js/stdlib/pull/11780)
-   [`10c631c`](https://github.com/stdlib-js/stdlib/commit/10c631c71f13f182aada47303cb5dced6e69bbec) - add `toRot90` to namespace
-   [`3637eb8`](https://github.com/stdlib-js/stdlib/commit/3637eb8e5767a32f8c5c78682fd6c9aebc0a7b09) - add `toRot180` to namespace
-   [`37197d9`](https://github.com/stdlib-js/stdlib/commit/37197d9632d9c94987cf1a9e0736e56fb477c76a) - add `ndarray/base/to-rot180` [(#11778)](https://github.com/stdlib-js/stdlib/pull/11778)
-   [`e1c8c4d`](https://github.com/stdlib-js/stdlib/commit/e1c8c4d056e8395586d3134a8192ce1d0d3d3fbf) - add `ndarray/to-rot90` [(#11775)](https://github.com/stdlib-js/stdlib/pull/11775)
-   [`ec583b8`](https://github.com/stdlib-js/stdlib/commit/ec583b81d55d0eadcfcb64c23f96966a4bc9224d) - add `toRotl90` to namespace
-   [`992523c`](https://github.com/stdlib-js/stdlib/commit/992523c21987f7c5134463a373caebcdc2212517) - add `rotl90` to namespace
-   [`bacb8fa`](https://github.com/stdlib-js/stdlib/commit/bacb8fab250b7b74d8867f103d28b6200bb64261) - add `rot180` to namespace
-   [`781bf08`](https://github.com/stdlib-js/stdlib/commit/781bf085f9de03c9c3ccbf989d20f20025a77de4) - add `ndarray/rot180` [(#11772)](https://github.com/stdlib-js/stdlib/pull/11772)
-   [`c4e9971`](https://github.com/stdlib-js/stdlib/commit/c4e9971c33c8463e72c440116ca0fa0cfb3f580b) - add `ndarray/rotl90` [(#11773)](https://github.com/stdlib-js/stdlib/pull/11773)
-   [`226ee9d`](https://github.com/stdlib-js/stdlib/commit/226ee9d574db47f41dae9c13cece3c6b47925d78) - add `ndarray/base/to-rotl90` [(#11776)](https://github.com/stdlib-js/stdlib/pull/11776)
-   [`9d3b90d`](https://github.com/stdlib-js/stdlib/commit/9d3b90d4f3464f0aa73a4fcf5ac1eb1dcdf5bf96) - add `toRotr90` to namespace
-   [`575ae77`](https://github.com/stdlib-js/stdlib/commit/575ae7709faa304df83a96aa99994cd93611835f) - add `appendSingletonDimensions` to namespace
-   [`44ec734`](https://github.com/stdlib-js/stdlib/commit/44ec734bbf65622c8e5ba4cae897f0f0f19bcd85) - add `toRot90` to namespace
-   [`5a57084`](https://github.com/stdlib-js/stdlib/commit/5a570843aa35513c4061dda9b45151d406f53ccf) - add `ndarray/to-rotr90` [(#11770)](https://github.com/stdlib-js/stdlib/pull/11770)
-   [`8cb6c7c`](https://github.com/stdlib-js/stdlib/commit/8cb6c7c7a1d109ec00a04312ecf23532036f45ac) - add `ndarray/base/append-singleton-dimensions` [(#11782)](https://github.com/stdlib-js/stdlib/pull/11782)
-   [`94fc2ce`](https://github.com/stdlib-js/stdlib/commit/94fc2ced847969980cae2241b175f0f9f799658e) - add `ndarray/base/to-rot90` [(#11748)](https://github.com/stdlib-js/stdlib/pull/11748)
-   [`c88ea56`](https://github.com/stdlib-js/stdlib/commit/c88ea56a2f3acfe5ce345108eb42ea991b689d3f) - add `toRotr90` to namespace
-   [`465a072`](https://github.com/stdlib-js/stdlib/commit/465a072ec949832752bd1aa2bdb7a3b165e90763) - add `ndarray/base/to-rotr90` [(#11747)](https://github.com/stdlib-js/stdlib/pull/11747)
-   [`bb94409`](https://github.com/stdlib-js/stdlib/commit/bb944095335edac473c0c655d7300228ed856ca5) - add `rot90` to namespace
-   [`902e522`](https://github.com/stdlib-js/stdlib/commit/902e522762ec678bc548d6a503d5a94046e708f1) - add `ndarray/rot90` [(#11705)](https://github.com/stdlib-js/stdlib/pull/11705)
-   [`7c878a8`](https://github.com/stdlib-js/stdlib/commit/7c878a8c3103503f9a2f7782861e3b9ccfeb33e5) - add `rot180` to namespace
-   [`2a4f2f1`](https://github.com/stdlib-js/stdlib/commit/2a4f2f1edc5a5e3455b9be6a5390120e7b43ff79) - add `reinterpretBoolean` to namespace
-   [`f226fa6`](https://github.com/stdlib-js/stdlib/commit/f226fa66bbf9772a84b0d23ae2228ae5d56e7656) - add `reinterpretComplex64` to namespace
-   [`fdae0a5`](https://github.com/stdlib-js/stdlib/commit/fdae0a5ff47f23a9cde10ce84959d607b22b0b3f) - add `ndarray/base/rot180` [(#11704)](https://github.com/stdlib-js/stdlib/pull/11704)
-   [`be023a5`](https://github.com/stdlib-js/stdlib/commit/be023a595aa7a1e537c1bf38bcf66a3acb2bdb41) - add `ndarray/base/reinterpret-boolean` [(#11707)](https://github.com/stdlib-js/stdlib/pull/11707)
-   [`c1d72a0`](https://github.com/stdlib-js/stdlib/commit/c1d72a00c3832ccd0c0177649767fa291bc2d67a) - add `ndarray/base/reinterpret-complex64` [(#11706)](https://github.com/stdlib-js/stdlib/pull/11706)
-   [`4a00996`](https://github.com/stdlib-js/stdlib/commit/4a0099621945f4fb17cd8bde8d7375715e309b6e) - add `reinterpret-complex128` to namespace
-   [`8860b05`](https://github.com/stdlib-js/stdlib/commit/8860b05c83ef17376bfa54b47c2aaa57a92b2fe1) - add `rot90` to namespace
-   [`ac1d507`](https://github.com/stdlib-js/stdlib/commit/ac1d5075defbd8d150a4102d9bab8b85c66caa68) - add `broadcastScalarLike` to namespace
-   [`7368bff`](https://github.com/stdlib-js/stdlib/commit/7368bff8ade81ae99638f53ceacc8b5ab5d04c74) - add `ndarray/base/rot90` [(#11660)](https://github.com/stdlib-js/stdlib/pull/11660)
-   [`82f105c`](https://github.com/stdlib-js/stdlib/commit/82f105ccb1920ec6f48d0af692819a1da40d3b7f) - add `ndarray/broadcast-scalar-like` [(#11630)](https://github.com/stdlib-js/stdlib/pull/11630)
-   [`1615c51`](https://github.com/stdlib-js/stdlib/commit/1615c51bd03478de8adedf82e5718ea48ecba290) - add `ndarray/base/reinterpret-complex128` [(#11629)](https://github.com/stdlib-js/stdlib/pull/11629)
-   [`1ab30a1`](https://github.com/stdlib-js/stdlib/commit/1ab30a16866d523544f06017e56a70e68d9933cf) - add `rotl90` to namespace
-   [`9ef9c56`](https://github.com/stdlib-js/stdlib/commit/9ef9c56b8d3fccad2b75d4f4316f7a99fa5bc660) - add `ndarray/base/rotl90` [(#11633)](https://github.com/stdlib-js/stdlib/pull/11633)
-   [`3b2c72e`](https://github.com/stdlib-js/stdlib/commit/3b2c72e1a3a24bdba3702b64269cab622481e240) - add `rotr90` to namespace
-   [`a44f4d3`](https://github.com/stdlib-js/stdlib/commit/a44f4d395d772927cb9f6435b939580d4c4ad783) - add `ndarray/rotr90` [(#11631)](https://github.com/stdlib-js/stdlib/pull/11631)
-   [`6117db9`](https://github.com/stdlib-js/stdlib/commit/6117db9a02e613a5a5dc02e2d948c1d900c93739) - add `hconcat` to namespace
-   [`50e53a1`](https://github.com/stdlib-js/stdlib/commit/50e53a18d36e39662e7bf8f69e720f5df5cc9df1) - add `ndarray/hconcat` [(#11583)](https://github.com/stdlib-js/stdlib/pull/11583)
-   [`aaa6e06`](https://github.com/stdlib-js/stdlib/commit/aaa6e06422092ba41c57fc3dfb2a8b833edd0163) - add `vconcat` to namespace
-   [`560eaba`](https://github.com/stdlib-js/stdlib/commit/560eaba74ab49beef39d2cc8c4cdda08d5c1060f) - add `ndarray/vconcat` [(#11581)](https://github.com/stdlib-js/stdlib/pull/11581)
-   [`bbac071`](https://github.com/stdlib-js/stdlib/commit/bbac07144b6a85eb308745484ad491ce45bcd0f8) - add `atleast1d`, `atleast2d`, and `atleast3d` to namespace
-   [`7352d14`](https://github.com/stdlib-js/stdlib/commit/7352d144ee581fe70403014ce705c1463a23e171) - add `rowcat` to namespace
-   [`7633424`](https://github.com/stdlib-js/stdlib/commit/7633424ed747388a8b509d88a890372486c96aa3) - add `ndarray/base/atleast3d` [(#11548)](https://github.com/stdlib-js/stdlib/pull/11548)
-   [`7d01b62`](https://github.com/stdlib-js/stdlib/commit/7d01b625eefc60a1044b721a3cf619b70b2bcbfd) - add `ndarray/base/atleast1d` [(#11540)](https://github.com/stdlib-js/stdlib/pull/11540)
-   [`f0ac25a`](https://github.com/stdlib-js/stdlib/commit/f0ac25a6707662e3d5903146f6bcf47a74daa029) - add `ndarray/base/atleast2d` [(#11541)](https://github.com/stdlib-js/stdlib/pull/11541)
-   [`b0cffa6`](https://github.com/stdlib-js/stdlib/commit/b0cffa6efa0aa05fa53e54874ad1523caa66f773) - add `ndarray/rowcat` [(#11535)](https://github.com/stdlib-js/stdlib/pull/11535)
-   [`414d61b`](https://github.com/stdlib-js/stdlib/commit/414d61b8adf854cfa4582bd9659c760b03bc40a7) - add `colcat` to namespace
-   [`648e90d`](https://github.com/stdlib-js/stdlib/commit/648e90d07d66f130eca610f79242ceea902f9e10) - add `ndarray/colcat` [(#11527)](https://github.com/stdlib-js/stdlib/pull/11527)
-   [`80e9b07`](https://github.com/stdlib-js/stdlib/commit/80e9b07afb5318780a47d362a34e4ee41b39cd81) - add `trues`, `falses`, and `tile` to namespace
-   [`909028f`](https://github.com/stdlib-js/stdlib/commit/909028f730cd82c58cfbdb635ebc602e907ba956) - add `ndarray/base/trues` [(#11528)](https://github.com/stdlib-js/stdlib/pull/11528)
-   [`85543bf`](https://github.com/stdlib-js/stdlib/commit/85543bf5fd13e8014bfa2b81ce950f5172d4d4b0) - add `ndarray/base/falses` [(#11529)](https://github.com/stdlib-js/stdlib/pull/11529)
-   [`a12ba0a`](https://github.com/stdlib-js/stdlib/commit/a12ba0a26b7e11e99b04627e57a1dd2f21ca4ad0) - add `ndarray/base/tile` [(#11499)](https://github.com/stdlib-js/stdlib/pull/11499)
-   [`97fd5b7`](https://github.com/stdlib-js/stdlib/commit/97fd5b7de7e74e99e0ffb4ccd27c5ae555aa02cb) - add `toUnflattened` to namespace
-   [`737511b`](https://github.com/stdlib-js/stdlib/commit/737511bad0cbe580a8771094f13ef75fd8975f01) - add `ndarray/base/to-unflattened` [(#11493)](https://github.com/stdlib-js/stdlib/pull/11493)
-   [`886ad4c`](https://github.com/stdlib-js/stdlib/commit/886ad4c592bb63614a1aedc2f6db0895eb737a01) - add `fullBy` to namespace
-   [`7353aa8`](https://github.com/stdlib-js/stdlib/commit/7353aa8cd76a9e27f13092e40a556c49b0df231e) - add `ndarray/base/full-by` [(#11310)](https://github.com/stdlib-js/stdlib/pull/11310)
-   [`08b7638`](https://github.com/stdlib-js/stdlib/commit/08b76385da8c244e4256e361e4b0d717966642cb) - add `unflatten` to namespace
-   [`63c4c05`](https://github.com/stdlib-js/stdlib/commit/63c4c057c630dc607b336c37e1cfc4b5e6ceac3d) - add `ndarray/base/unflatten` [(#10706)](https://github.com/stdlib-js/stdlib/pull/10706)
-   [`ef49a3e`](https://github.com/stdlib-js/stdlib/commit/ef49a3e72514684846fcf77b42c084e080ad5902) - add `removeSingletonDimensions` to namespace
-   [`c7633e9`](https://github.com/stdlib-js/stdlib/commit/c7633e9c62c55e333ad23d7f240fcab45fd25d98) - add `ndarray/remove-singleton-dimensions` [(#10807)](https://github.com/stdlib-js/stdlib/pull/10807)
-   [`3a4c3c1`](https://github.com/stdlib-js/stdlib/commit/3a4c3c1c8985cdd90373832b303a818d8e42785d) - add `rotr90` to namespace
-   [`cda31f5`](https://github.com/stdlib-js/stdlib/commit/cda31f53eb384a004a50c4249cb6e7d0795285d5) - add `ndarray/base/rotr90` [(#11030)](https://github.com/stdlib-js/stdlib/pull/11030)
-   [`142964b`](https://github.com/stdlib-js/stdlib/commit/142964bca2c6774129f0807bcb9786ebc373646d) - refactor declarations to satisfy TS's structural typing
-   [`aac0a2b`](https://github.com/stdlib-js/stdlib/commit/aac0a2be45cc8c0d70542b91d4ac3a958ea4881d) - add `ndarray2string` to namespace
-   [`47e4985`](https://github.com/stdlib-js/stdlib/commit/47e4985d18efb25b0fc00c6818fccdf547c9113e) - add `ndarray/to-string` [(#10899)](https://github.com/stdlib-js/stdlib/pull/10899)
-   [`8dbfe60`](https://github.com/stdlib-js/stdlib/commit/8dbfe608b990c4e12c729daa01489de8f6b56ac3) - add support for dtype instances
-   [`28d3e7d`](https://github.com/stdlib-js/stdlib/commit/28d3e7d6b05b312ebf14896cb0d8593902e443cb) - update `ndarray/base` TypeScript declarations [(#11166)](https://github.com/stdlib-js/stdlib/pull/11166)
-   [`364e294`](https://github.com/stdlib-js/stdlib/commit/364e294fbd4ebd149d86b8f7996da4b00b6c6b3b) - add `nulls` to namespace
-   [`f1ab973`](https://github.com/stdlib-js/stdlib/commit/f1ab9738a81b32e0bcd49a2661b0023bbc4ca84f) - add `nans` to namespace
-   [`751b29f`](https://github.com/stdlib-js/stdlib/commit/751b29f4675e211127d6b24211d9bf655bcbac2c) - add `ndarray/base/nans` [(#11144)](https://github.com/stdlib-js/stdlib/pull/11144)
-   [`7d2950a`](https://github.com/stdlib-js/stdlib/commit/7d2950a6283b33a6020a6d7622e1c31228876fdf) - add `ndarray/base/nulls` [(#11145)](https://github.com/stdlib-js/stdlib/pull/11145)
-   [`569131f`](https://github.com/stdlib-js/stdlib/commit/569131f478009cf40b7c3810ac6b1a084634283d) - update `ndarray/base` TypeScript declarations [(#11149)](https://github.com/stdlib-js/stdlib/pull/11149)
-   [`4b2a4ab`](https://github.com/stdlib-js/stdlib/commit/4b2a4ab1c67f6ce6df86e03c93f3d7ccd9382b70) - update `ndarray` TypeScript declarations [(#11150)](https://github.com/stdlib-js/stdlib/pull/11150)
-   [`475f496`](https://github.com/stdlib-js/stdlib/commit/475f4962d86ed3c562800dce759c958a52e6a15e) - add `ones` to namespace
-   [`ded14cf`](https://github.com/stdlib-js/stdlib/commit/ded14cff1642c79ac122cc05b65e911cc24ec2ac) - add `ndarray/ones`
-   [`e00d73a`](https://github.com/stdlib-js/stdlib/commit/e00d73a3cb8c5355a46771ed5630d178e25ec0f4) - add `onesLike` to namespace
-   [`d200536`](https://github.com/stdlib-js/stdlib/commit/d200536a79672d3a31022f894a63acdf08b79159) - add `ndarray/base/ones-like`
-   [`baef022`](https://github.com/stdlib-js/stdlib/commit/baef0223f86db141fa6a1dabc15ec6c5fa2f0f59) - update `ndarray/base` TypeScript declarations [(#11131)](https://github.com/stdlib-js/stdlib/pull/11131)
-   [`91e532c`](https://github.com/stdlib-js/stdlib/commit/91e532cf02003c24e6ee03c0d60d24b32169df4e) - add `ones` to namespace
-   [`78bcb59`](https://github.com/stdlib-js/stdlib/commit/78bcb5902c6120dfcf9e8472a6ce8c3d4f61968f) - add `ndarray/base/ones`
-   [`b6cd4ce`](https://github.com/stdlib-js/stdlib/commit/b6cd4ce12c9a6a123963dca5e8b8bd9647f2ac47) - update `ndarray/base` TypeScript declarations [(#11113)](https://github.com/stdlib-js/stdlib/pull/11113)
-   [`0a0d966`](https://github.com/stdlib-js/stdlib/commit/0a0d966d4d29db076510cabadc79aa66a037ec28) - add `full` to namespace
-   [`204c9d9`](https://github.com/stdlib-js/stdlib/commit/204c9d9ac9befd22cce40a0f9b6db373dd6d62df) - add `ndarray/base/full` [(#11017)](https://github.com/stdlib-js/stdlib/pull/11017)
-   [`af91b63`](https://github.com/stdlib-js/stdlib/commit/af91b6343883ad338f02e4930bae849b10c36cf8) - add `assignScalar` to namespace
-   [`9cdcdaa`](https://github.com/stdlib-js/stdlib/commit/9cdcdaa02def03413192fa975055590f4179c766) - add `ndarray/base/assign-scalar` [(#11029)](https://github.com/stdlib-js/stdlib/pull/11029)
-   [`da4d88c`](https://github.com/stdlib-js/stdlib/commit/da4d88c64f605abb92f06579bbc166cec7cea45d) - update `ndarray` TypeScript declarations [(#11084)](https://github.com/stdlib-js/stdlib/pull/11084)
-   [`2de635b`](https://github.com/stdlib-js/stdlib/commit/2de635b53a4366fbcc55f5c648871fd3a59f0b99) - add `ndarray2localeString` to namespace
-   [`42656f4`](https://github.com/stdlib-js/stdlib/commit/42656f425904ee6bb2608459bc6be406cd8e827f) - add `ndarray/to-locale-string` [(#10898)](https://github.com/stdlib-js/stdlib/pull/10898)
-   [`d597c1d`](https://github.com/stdlib-js/stdlib/commit/d597c1d7b7dcb6b9a8d30e93b0042b61b0b2f130) - update `ndarray` TypeScript declarations [(#11048)](https://github.com/stdlib-js/stdlib/pull/11048)
-   [`02c34bc`](https://github.com/stdlib-js/stdlib/commit/02c34bcc0cdd0ebba2f0fc8c311534aebf1ede2a) - add `everyBy` to namespace
-   [`37969ad`](https://github.com/stdlib-js/stdlib/commit/37969adc28a67964a680c4205775d12383d02938) - add `ndarray/every-by` [(#11012)](https://github.com/stdlib-js/stdlib/pull/11012)
-   [`c412a6e`](https://github.com/stdlib-js/stdlib/commit/c412a6efedf30e63a34d2ac7850bd69fc89e6f48) - add `toFlippedud` to namespace
-   [`12cbc6b`](https://github.com/stdlib-js/stdlib/commit/12cbc6bfe422012e85e51affa6411c6779251d5e) - add `toFlippedlr` to namespace
-   [`1df171f`](https://github.com/stdlib-js/stdlib/commit/1df171ff8d9df70a0c7ea21a2b1b4fc3c71cd4c8) - add `ndarray/to-flippedud` [(#11031)](https://github.com/stdlib-js/stdlib/pull/11031)
-   [`a1f8442`](https://github.com/stdlib-js/stdlib/commit/a1f8442b4ed11aceb97c2b5e6e7e8fdc18d8317b) - add `ndarray/to-flippedlr` [(#11016)](https://github.com/stdlib-js/stdlib/pull/11016)
-   [`98b02ad`](https://github.com/stdlib-js/stdlib/commit/98b02adb85c1a0644510dddd2fab2c1b6b61c2eb) - update `ndarray/base` TypeScript declarations [(#10584)](https://github.com/stdlib-js/stdlib/pull/10584)
-   [`b77641d`](https://github.com/stdlib-js/stdlib/commit/b77641d288f89a5333abf07b421cf54e575c5d03) - update `ndarray/base` TypeScript declarations [(#10558)](https://github.com/stdlib-js/stdlib/pull/10558)
-   [`2db642e`](https://github.com/stdlib-js/stdlib/commit/2db642edf40e64407f05bcffcb3f0cdae718f8aa) - update `ndarray` TypeScript declarations [(#10560)](https://github.com/stdlib-js/stdlib/pull/10560)
-   [`f91aca6`](https://github.com/stdlib-js/stdlib/commit/f91aca6650536cb46c7b4c41bd05a2a37e0fe475) - add `maybeBroadcastArrayExceptDimensions` to namespace
-   [`5324e96`](https://github.com/stdlib-js/stdlib/commit/5324e9618a4b8688b4792ccceb146b348d9a9f2f) - add `ndarray/base/maybe-broadcast-array-except-dimensions` [(#10413)](https://github.com/stdlib-js/stdlib/pull/10413)
-   [`9df924b`](https://github.com/stdlib-js/stdlib/commit/9df924b5f0b773c8b06d06b40e54dee75059ce08) - add writable parameter support to `ndarray/base/transpose` (#10474) [(#10474)](https://github.com/stdlib-js/stdlib/pull/10474)
-   [`e947540`](https://github.com/stdlib-js/stdlib/commit/e947540a4e87841d7bf140094e20b2768250de11) - add writable parameter to `ndarray/base/remove-singleton-dimensions` [(#9667)](https://github.com/stdlib-js/stdlib/pull/9667)
-   [`e5af570`](https://github.com/stdlib-js/stdlib/commit/e5af57010dbb7c873ea46afe2662c8ceb44ac637) - add `atleastnd` to namespace
-   [`53caca8`](https://github.com/stdlib-js/stdlib/commit/53caca808d0b9aad069992056c6fe64b0c780e8f) - add `ndarray/base/atleastnd` [(#10422)](https://github.com/stdlib-js/stdlib/pull/10422)
-   [`9221bdb`](https://github.com/stdlib-js/stdlib/commit/9221bdb56bac8544a387c8b8f74ae69ae5ec2961) - add `toTransposed` to namespace
-   [`5606366`](https://github.com/stdlib-js/stdlib/commit/560636601a3ebbc74e58ba18752ba832c3548215) - add `ndarray/base/to-transposed` [(#10499)](https://github.com/stdlib-js/stdlib/pull/10499)
-   [`01a25b3`](https://github.com/stdlib-js/stdlib/commit/01a25b340fc172d9754d027cc09330e0be32babb) - add `unflattenShape` to namespace
-   [`4049c73`](https://github.com/stdlib-js/stdlib/commit/4049c7358fb474ef3b7c3f1a1dc94206c37fd105) - add `ndarray/base/unflatten-shape` [(#10441)](https://github.com/stdlib-js/stdlib/pull/10441)
-   [`0d32b1b`](https://github.com/stdlib-js/stdlib/commit/0d32b1b98dc0bf319b6330e9535e2a3ba0980adf) - add `toReversedDimension` to namespace
-   [`287c085`](https://github.com/stdlib-js/stdlib/commit/287c08582a945209e4b6da083fbd8102b8bf8321) - add `ndarray/to-reversed-dimension` [(#10058)](https://github.com/stdlib-js/stdlib/pull/10058)
-   [`e7a30dc`](https://github.com/stdlib-js/stdlib/commit/e7a30dcc468a1db97d78ae16cea85090a13d5fac) - add `broadcastScalar` to namespace
-   [`6bc5ee5`](https://github.com/stdlib-js/stdlib/commit/6bc5ee550629c3aaae7687630c315d607c185ba9) - add `ndarray/broadcast-scalar` [(#9916)](https://github.com/stdlib-js/stdlib/pull/9916)
-   [`e8b00ab`](https://github.com/stdlib-js/stdlib/commit/e8b00abfb7e1a012c9df982553c6ede3f6b261d9) - add `unshift` to namespace
-   [`d703ebd`](https://github.com/stdlib-js/stdlib/commit/d703ebd30fb8f62c7e3718074648bb901de0c267) - add `spreadDimensions` to namespace
-   [`853269d`](https://github.com/stdlib-js/stdlib/commit/853269d40f022bbeb9dfb3b751ec9e3da769e1db) - add `some` to namespace
-   [`e4dc41b`](https://github.com/stdlib-js/stdlib/commit/e4dc41b5cb957c29d5035de9f1a03b23596f5df2) - add `push` to namespace
-   [`2b44a14`](https://github.com/stdlib-js/stdlib/commit/2b44a14f3e9320f09189749176998ed6ce21d459) - add `prependSingletonDimensions` to namespace
-   [`6438f89`](https://github.com/stdlib-js/stdlib/commit/6438f8920f0cdbb525f7b1a1b4c818806e48da2b) - add `flipud` to namespace
-   [`5a4177b`](https://github.com/stdlib-js/stdlib/commit/5a4177bef249b76469c6cd06218acf33e72762d5) - add `fliplr` to namespace
-   [`9a7bd40`](https://github.com/stdlib-js/stdlib/commit/9a7bd407645ceeac99c6ac8bf46a905dad66739d) - add `flattenFromBy` to namespace
-   [`f53b521`](https://github.com/stdlib-js/stdlib/commit/f53b521efeef869b0ef0ccf07e878bdeaa2fed12) - add `findLast` to namespace
-   [`39c40c5`](https://github.com/stdlib-js/stdlib/commit/39c40c569825bc185a8e8a802452ed1ebaed7ece) - add `concat1d` to namespace
-   [`78d37a0`](https://github.com/stdlib-js/stdlib/commit/78d37a025058a2260ccfe38ff5ead8ab9e09af3e) - add `scalar2ndarrayLike` to namespace
-   [`2b0c11f`](https://github.com/stdlib-js/stdlib/commit/2b0c11f5339edc83e5de241d702230e73552136d) - add `ndarray/from-scalar-like` [(#9940)](https://github.com/stdlib-js/stdlib/pull/9940)
-   [`793a38c`](https://github.com/stdlib-js/stdlib/commit/793a38c29f31677807e0cf6748f1ca54fbbef4ec) - add `toLocaleString` method to `ndarray/base/ctor` [(#9435)](https://github.com/stdlib-js/stdlib/pull/9435)
-   [`7b69002`](https://github.com/stdlib-js/stdlib/commit/7b69002e03bd424815f80e156e0994f150e80175) - ensure support for non-string dtypes and update tests to use functional accessors
-   [`aa9da1e`](https://github.com/stdlib-js/stdlib/commit/aa9da1e984009479baafb731970c49c0e2b0d423) - update `ndarray/base` TypeScript declarations [(#9935)](https://github.com/stdlib-js/stdlib/pull/9935)
-   [`3d21748`](https://github.com/stdlib-js/stdlib/commit/3d2174821f71a70dbb3052da07e0a3b3f6dfbaa0) - add function to return the index offset in units of elements
-   [`dd45a8f`](https://github.com/stdlib-js/stdlib/commit/dd45a8fcec70ba4716ec67606a448721a723f54b) - add function to return a dimension stride in units of elements
-   [`b00ba84`](https://github.com/stdlib-js/stdlib/commit/b00ba84689ed039d0896209f94716c187cd6cccb) - add function for returning the number of bytes per ndarray element
-   [`1e5789c`](https://github.com/stdlib-js/stdlib/commit/1e5789c70b7400b0ff1cd71d06798c1e5b26f16b) - add `blockSize` to namespace
-   [`a6117b1`](https://github.com/stdlib-js/stdlib/commit/a6117b1bd697083439d740567d41cbfa754f68ab) - add `quinaryBlockSize` to namespace
-   [`c6dca39`](https://github.com/stdlib-js/stdlib/commit/c6dca39c634f8c016dc6fa4d0330a47bba977eaf) - add `quaternaryBlockSize` to namespace
-   [`2d51ff6`](https://github.com/stdlib-js/stdlib/commit/2d51ff6a1af79d361401ff928fb755bfaa1170f7) - add `ndarray/base/tiling-block-size`
-   [`9c75b30`](https://github.com/stdlib-js/stdlib/commit/9c75b302a82df9b6c580b9f8afc647773e5684a3) - add `ndarray/base/quinary-tiling-block-size` [(#9871)](https://github.com/stdlib-js/stdlib/pull/9871)
-   [`d84de96`](https://github.com/stdlib-js/stdlib/commit/d84de9698683c20fa3b67eb9d2a615a403f6b707) - add `ndarray/base/quaternary-tiling-block-size` [(#9838)](https://github.com/stdlib-js/stdlib/pull/9838)
-   [`8f8998f`](https://github.com/stdlib-js/stdlib/commit/8f8998f02831c2db69698a26769916d68acfe54f) - update `ndarray/base` TypeScript declarations [(#9913)](https://github.com/stdlib-js/stdlib/pull/9913)
-   [`b6d8bcc`](https://github.com/stdlib-js/stdlib/commit/b6d8bcc8e3a285d4f874748191904580321aa0e8) - add `quinaryLoopOrder` to namespace
-   [`f3a6bc0`](https://github.com/stdlib-js/stdlib/commit/f3a6bc070f6ac5e2dee1374534ba6b0c134e4db6) - add `quaternaryLoopOrder` to namespace
-   [`02b9b76`](https://github.com/stdlib-js/stdlib/commit/02b9b7662449c9a04917e1353a8b53ff85df45d4) - add `broadcastScalarLike` to namespace
-   [`483630f`](https://github.com/stdlib-js/stdlib/commit/483630fecc6f60fb8fbbe4066d37a95e3dd1e48e) - add `ndarray/base/broadcast-scalar-like` [(#9893)](https://github.com/stdlib-js/stdlib/pull/9893)
-   [`ebe7a8b`](https://github.com/stdlib-js/stdlib/commit/ebe7a8b476f13186ac83014965e4b60e502e6135) - add `ndarray/base/quaternary-loop-interchange-order` [(#9832)](https://github.com/stdlib-js/stdlib/pull/9832)
-   [`4641a30`](https://github.com/stdlib-js/stdlib/commit/4641a30d086f904746679c39e05898ecc65a3778) - add `ndarray/base/quinary-loop-interchange-order` [(#9870)](https://github.com/stdlib-js/stdlib/pull/9870)
-   [`709563c`](https://github.com/stdlib-js/stdlib/commit/709563c0d7337b5c0632d1988fb263cf39305f86) - update `ndarray/base` TypeScript declarations [(#9716)](https://github.com/stdlib-js/stdlib/pull/9716)
-   [`f738a37`](https://github.com/stdlib-js/stdlib/commit/f738a37c1cc32a740c7ecc4cbc7982eca26f67d2) - add `ternaryBlockSize` to namespace
-   [`b490370`](https://github.com/stdlib-js/stdlib/commit/b49037059ac498f7e864cb83f0cf59b3feb3b459) - add `ternaryLoopOrder` to namespace
-   [`88e4096`](https://github.com/stdlib-js/stdlib/commit/88e4096e8e5941fecc15ef2fd2d5b27e91d69233) - add `ternary` to namespace
-   [`5fbedba`](https://github.com/stdlib-js/stdlib/commit/5fbedba2f71e2c6a20c33f0de574d0060536c0f5) - add `ternaryOutputDataType` to namespace
-   [`9d38a93`](https://github.com/stdlib-js/stdlib/commit/9d38a9324e99a3a00f733b30a37510e8d1e4b6a4) - add `ndarray/base/ternary-output-dtype`
-   [`c6e2443`](https://github.com/stdlib-js/stdlib/commit/c6e24436d222d609c3ea153fd81f31e1d16451bc) - add `ndarray/base/ternary` [(#9566)](https://github.com/stdlib-js/stdlib/pull/9566)
-   [`1aff763`](https://github.com/stdlib-js/stdlib/commit/1aff763c61863b7d737a699db89729d2bba0e1bc) - add `ndarray/spread-dimensions` [(#9424)](https://github.com/stdlib-js/stdlib/pull/9424)
-   [`3c567b6`](https://github.com/stdlib-js/stdlib/commit/3c567b634cf5e5fa5e31b64f94206db5b4a88133) - update `ndarray/base` TypeScript declarations (#9640) [(#9640)](https://github.com/stdlib-js/stdlib/pull/9640)
-   [`483acba`](https://github.com/stdlib-js/stdlib/commit/483acba3dbcea263aa0014a2db41e1c073f8338b) - add `ndarray/find-last` [(#8724)](https://github.com/stdlib-js/stdlib/pull/8724)
-   [`fd99657`](https://github.com/stdlib-js/stdlib/commit/fd99657f0da9706d3c1d7b03c5f9caf97069d3df) - add `ndarray/prepend-singleton-dimensions` [(#9478)](https://github.com/stdlib-js/stdlib/pull/9478)
-   [`f475c84`](https://github.com/stdlib-js/stdlib/commit/f475c843a4b1579eef6533e464e4c16766d7ecdd) - add writable parameter to `ndarray/base/expand-dimensions` [(#9476)](https://github.com/stdlib-js/stdlib/pull/9476)
-   [`f40ccb7`](https://github.com/stdlib-js/stdlib/commit/f40ccb75929e92538b8c366145589addccdaafbe) - add `ndarray/base/ternary-loop-interchange-order` [(#9499)](https://github.com/stdlib-js/stdlib/pull/9499)
-   [`1f79854`](https://github.com/stdlib-js/stdlib/commit/1f798549409c47de0261c5396dccf64012e54a9c) - add `ndarray/base/ternary-tiling-block-size` [(#9495)](https://github.com/stdlib-js/stdlib/pull/9495)
-   [`327cda9`](https://github.com/stdlib-js/stdlib/commit/327cda9b2dda086b20da9ce256df388573486946) - update `ndarray` TypeScript declarations [(#9508)](https://github.com/stdlib-js/stdlib/pull/9508)
-   [`a7cbc8d`](https://github.com/stdlib-js/stdlib/commit/a7cbc8dbdbd69453891b1d5ffc1fcca9126910e2) - move optional argument to options object in `ndarray/concat` [(#9480)](https://github.com/stdlib-js/stdlib/pull/9480)
-   [`34a837f`](https://github.com/stdlib-js/stdlib/commit/34a837fc5f24b1b2d91a63e655d52203112d605b) - update `ndarray/base` TypeScript declarations [(#9447)](https://github.com/stdlib-js/stdlib/pull/9447)
-   [`7473138`](https://github.com/stdlib-js/stdlib/commit/7473138141acc4be120535f84160d49f836b86be) - add writable parameter to `ndarray/base/prepend-singleton-dimensions` [(#9426)](https://github.com/stdlib-js/stdlib/pull/9426)
-   [`b1623fe`](https://github.com/stdlib-js/stdlib/commit/b1623fe2c183124b2eb55736b4314329aea2856a) - update `ndarray/base` TypeScript declarations [(#9420)](https://github.com/stdlib-js/stdlib/pull/9420)
-   [`50367fe`](https://github.com/stdlib-js/stdlib/commit/50367fe8a498ac1e3e80fe688eb5c3df2d57a82d) - add `toFlippedud` to namespace
-   [`e7d3d48`](https://github.com/stdlib-js/stdlib/commit/e7d3d486d1a9fc72f471b845d14f076d4f94ae60) - add `toFlippedlr` to namespace
-   [`1972ac5`](https://github.com/stdlib-js/stdlib/commit/1972ac52d4241dcd3523a859a5cfad4ba6184566) - add `toReversedDimension` to namespace
-   [`617c0f4`](https://github.com/stdlib-js/stdlib/commit/617c0f46c72c94a57fd571cddbcce1b06f342a57) - add `dtypes2strings` to namespace
-   [`a1169f1`](https://github.com/stdlib-js/stdlib/commit/a1169f183b26929e45d5a1293e1d27822e54b4be) - add `ndarray/base/dtypes2strings`
-   [`626f31e`](https://github.com/stdlib-js/stdlib/commit/626f31e5f7aa40d0dc64f48fa3b9c4f87f9bf30c) - update `ndarray/base` TypeScript declarations [(#9386)](https://github.com/stdlib-js/stdlib/pull/9386)
-   [`48c3c32`](https://github.com/stdlib-js/stdlib/commit/48c3c32ed78e8cad7b2719f2b2a0328a66e1c9e3) - add `ndarray/unshift` [(#9066)](https://github.com/stdlib-js/stdlib/pull/9066)
-   [`fdd3aa1`](https://github.com/stdlib-js/stdlib/commit/fdd3aa1bd398edec9c30a05569b05a3aba1897ec) - update `ndarray` TypeScript declarations [(#9335)](https://github.com/stdlib-js/stdlib/pull/9335)
-   [`2e0f8e6`](https://github.com/stdlib-js/stdlib/commit/2e0f8e6476ccc5194c02d472a327fb8a425fdfae) - add `ndarray/push` [(#9054)](https://github.com/stdlib-js/stdlib/pull/9054)
-   [`3feb022`](https://github.com/stdlib-js/stdlib/commit/3feb02271d5335920ebbd4ca0268f0a24340e168) - add `ndarray/flatten-from-by` [(#9040)](https://github.com/stdlib-js/stdlib/pull/9040)
-   [`d360fe5`](https://github.com/stdlib-js/stdlib/commit/d360fe525de98bfac66993c5c54b13fffccab822) - add `ndarray/base/to-reversed-dimension` [(#8852)](https://github.com/stdlib-js/stdlib/pull/8852)
-   [`f375981`](https://github.com/stdlib-js/stdlib/commit/f375981dd59f1ce6aa575e48bafa0e7998a7efdd) - add `ndarray/base/to-flippedud` [(#8849)](https://github.com/stdlib-js/stdlib/pull/8849)
-   [`1080085`](https://github.com/stdlib-js/stdlib/commit/1080085cbf97a2d217339594fda596759a49386b) - add `ndarray/base/to-flippedlr` [(#8848)](https://github.com/stdlib-js/stdlib/pull/8848)
-   [`c034ac5`](https://github.com/stdlib-js/stdlib/commit/c034ac5a8b15ac837619c50efa8db3266c897f8e) - add `ndarray/concat1d` [(#8584)](https://github.com/stdlib-js/stdlib/pull/8584)
-   [`493f0c2`](https://github.com/stdlib-js/stdlib/commit/493f0c2fe4ce47b5ea8e5fedd81ef68d028b83f9) - update `ndarray` TypeScript declarations
-   [`53295ce`](https://github.com/stdlib-js/stdlib/commit/53295ce482ae3c95cc80afd5295acbc9f2a476eb) - update `ndarray/base` TypeScript declarations
-   [`e24d1a7`](https://github.com/stdlib-js/stdlib/commit/e24d1a701a3cb60714f3d44c0ff87341dd0d870a) - update `ndarray/base/assert` TypeScript declarations
-   [`b1b2f82`](https://github.com/stdlib-js/stdlib/commit/b1b2f828fa547d05f7659b9bcb076aa0e32e28e5) - add `ndarray/flipud` [(#8588)](https://github.com/stdlib-js/stdlib/pull/8588)
-   [`f1fbeb4`](https://github.com/stdlib-js/stdlib/commit/f1fbeb47d9a2a6672bc9690b0b006534168e904a) - add `ndarray/fliplr` [(#8589)](https://github.com/stdlib-js/stdlib/pull/8589)
-   [`a2fd4d6`](https://github.com/stdlib-js/stdlib/commit/a2fd4d6929c7af4f33ebe97d53fec4b7a9bcbf33) - add `ndarray/some` [(#8514)](https://github.com/stdlib-js/stdlib/pull/8514)
-   [`4b6f051`](https://github.com/stdlib-js/stdlib/commit/4b6f0510d4773574101122924f20cb4d987c2b38) - add `complementShape` to namespace
-   [`903f141`](https://github.com/stdlib-js/stdlib/commit/903f1415351afbabd33b859b0888ad2daa02ecc0) - add `ndarray/base/complement-shape`
-   [`ba6c568`](https://github.com/stdlib-js/stdlib/commit/ba6c568030bf47a3b8c8b2297e5d87fc093ed93b) - add `toReversed` to namespace
-   [`853fe75`](https://github.com/stdlib-js/stdlib/commit/853fe75bce7b8374fd7545c493cc89391b20636f) - add `shift` to namespace
-   [`e7715c7`](https://github.com/stdlib-js/stdlib/commit/e7715c7f1f74f3734ba9b7d5d367ea02b415b66e) - add `reverseDimension` to namespace
-   [`d07a5e1`](https://github.com/stdlib-js/stdlib/commit/d07a5e192a71096281f503feafa37869eb3748d8) - add `reverse` to namespace
-   [`1fb2b08`](https://github.com/stdlib-js/stdlib/commit/1fb2b0825c39f1684e43d13c021250d18e39a0ac) - add `pop` to namespace
-   [`bcedc5c`](https://github.com/stdlib-js/stdlib/commit/bcedc5c77b7bf65e93889ed4eea5b4476a738c4a) - add `flattenFrom` to namespace
-   [`c556b67`](https://github.com/stdlib-js/stdlib/commit/c556b67ae35b5c82e6620c2b3d3c91a22ac041d2) - add `find` to namespace
-   [`4365728`](https://github.com/stdlib-js/stdlib/commit/436572826828fdd56092f08ea927f6d25ad3aa02) - add `concat` to namespace
-   [`8b5a852`](https://github.com/stdlib-js/stdlib/commit/8b5a852ce0854b3676ea6f6dc6ed03008b502883) - add `anyBy` to namespace
-   [`6509ab5`](https://github.com/stdlib-js/stdlib/commit/6509ab543ec9b712cccb2f1d2527b0257bda88c0) - add `any` to namespace
-   [`8e0d78b`](https://github.com/stdlib-js/stdlib/commit/8e0d78b71b20d19c573df9730e3891eaba82c1d3) - add `copy` to namespace
-   [`e23e0c4`](https://github.com/stdlib-js/stdlib/commit/e23e0c4afb1a711ddc091197ea4dac8888aca03f) - add `ndarray/copy` [(#8490)](https://github.com/stdlib-js/stdlib/pull/8490)
-   [`cad6845`](https://github.com/stdlib-js/stdlib/commit/cad68452e8d2a52ebe1ebfd74117d98197a4a568) - add `isComplexFloatingPointDataTypeChar` to namespace
-   [`b8c50f8`](https://github.com/stdlib-js/stdlib/commit/b8c50f8cb3942eeb670d144cb4089ff30ed7370b) - add `ndarray/base/assert/is-complex-floating-point-data-type-char`
-   [`a07dba7`](https://github.com/stdlib-js/stdlib/commit/a07dba7671e5c34b32277a26e8f2aa014f0868b4) - add `nullaryStrided1dDispatchFactory` to namespace
-   [`c2512eb`](https://github.com/stdlib-js/stdlib/commit/c2512eb60c1fea33fa164753e784a9ab3bd57451) - add `some` to namespace
-   [`8a3e72b`](https://github.com/stdlib-js/stdlib/commit/8a3e72b3478beaf05ef0f18326c6403debc51827) - add `shift` to namespace
-   [`8932249`](https://github.com/stdlib-js/stdlib/commit/8932249481c46eedb61ffc6e822560824ce26060) - add `pop` to namespace
-   [`c2ec9e2`](https://github.com/stdlib-js/stdlib/commit/c2ec9e21057480aa045e006da6c78babbeb29eee) - add `flattenShapeFrom` to namespace
-   [`136a4f7`](https://github.com/stdlib-js/stdlib/commit/136a4f78781b449c5c333f79768f6452c3084163) - add `dtypeAlignment` to namespace
-   [`9125dc2`](https://github.com/stdlib-js/stdlib/commit/9125dc20850e80b80ef9afbd6431b932b2924cef) - add `copy` to namespace
-   [`2b62970`](https://github.com/stdlib-js/stdlib/commit/2b62970851dfbb69e2c2d94ecb098fa741bc6617) - add `dtypeChars` to namespace
-   [`d5cb7ec`](https://github.com/stdlib-js/stdlib/commit/d5cb7ec32e06766b70f0c057472977a01c6643f1) - add `ndarray/base/dtype-chars`
-   [`1a6e701`](https://github.com/stdlib-js/stdlib/commit/1a6e701ed9749678827c69b83d4780bd96d78015) - add `ndarray/concat` [(#7969)](https://github.com/stdlib-js/stdlib/pull/7969)
-   [`dcafcbc`](https://github.com/stdlib-js/stdlib/commit/dcafcbc6ddad41e4cd12d46dad426fe80bf7eab3) - add `ndarray/base/some` [(#7653)](https://github.com/stdlib-js/stdlib/pull/7653)
-   [`f8c51b3`](https://github.com/stdlib-js/stdlib/commit/f8c51b3a7653d158c23babe3b0986bb20b8b4029) - add `ndarray/find` [(#4398)](https://github.com/stdlib-js/stdlib/pull/4398)
-   [`4b8a736`](https://github.com/stdlib-js/stdlib/commit/4b8a736be3db63bd001c4b556bf69f60045a9df2) - add `ndarray/base/copy` [(#8329)](https://github.com/stdlib-js/stdlib/pull/8329)
-   [`9d84704`](https://github.com/stdlib-js/stdlib/commit/9d8470471bc66b3a98da174b72a3ab4f9302744f) - add `ndarray/flatten-from` [(#8153)](https://github.com/stdlib-js/stdlib/pull/8153)
-   [`cb7cf8c`](https://github.com/stdlib-js/stdlib/commit/cb7cf8ce407731354c5b2861ffa659c8adbc3149) - add `ndarray/reverse-dimension` [(#8186)](https://github.com/stdlib-js/stdlib/pull/8186)
-   [`92b9d26`](https://github.com/stdlib-js/stdlib/commit/92b9d26a38360ed2b4b7a8f1fe21b31efc9192c8) - add `ndarray/to-reversed` [(#8149)](https://github.com/stdlib-js/stdlib/pull/8149)
-   [`53374b7`](https://github.com/stdlib-js/stdlib/commit/53374b70682123e2b0dab22b6f642a544bf31513) - add `ndarray/reverse` [(#8148)](https://github.com/stdlib-js/stdlib/pull/8148)
-   [`29cde0f`](https://github.com/stdlib-js/stdlib/commit/29cde0f6f44f4a6a4a70ff59b4ca2d2aab0ab4aa) - add `ndarray/shift` [(#8147)](https://github.com/stdlib-js/stdlib/pull/8147)
-   [`6760298`](https://github.com/stdlib-js/stdlib/commit/6760298d2f7e38a975e2f27b24edb0d258c9c218) - add `ndarray/pop` [(#8145)](https://github.com/stdlib-js/stdlib/pull/8145)
-   [`4520512`](https://github.com/stdlib-js/stdlib/commit/45205122924bc8f8c38b3552430ef0fabc6647ab) - add `ndarray/base/flatten-shape-from` [(#8151)](https://github.com/stdlib-js/stdlib/pull/8151)
-   [`534fbd0`](https://github.com/stdlib-js/stdlib/commit/534fbd0fab785e6e2b439cdf5966f0cbef47f570) - add `ndarray/base/shift` [(#8118)](https://github.com/stdlib-js/stdlib/pull/8118)
-   [`ba14b89`](https://github.com/stdlib-js/stdlib/commit/ba14b8911df283cc272c48d8d382df60f1a3e750) - add `ndarray/any-by` [(#8110)](https://github.com/stdlib-js/stdlib/pull/8110)
-   [`b5a916e`](https://github.com/stdlib-js/stdlib/commit/b5a916e413d8658977ab2383ec6fe411f90c557d) - update `ndarray/base` TypeScript declarations [(#8127)](https://github.com/stdlib-js/stdlib/pull/8127)
-   [`70e9b6c`](https://github.com/stdlib-js/stdlib/commit/70e9b6c1b5b3521412ed4a8fed9ab3de337ab661) - add `ndarray/base/pop` [(#8108)](https://github.com/stdlib-js/stdlib/pull/8108)
-   [`d3aa7cd`](https://github.com/stdlib-js/stdlib/commit/d3aa7cd53d20216c70ee74a8d4de32a80e97be71) - add `ndarray/any` [(#8113)](https://github.com/stdlib-js/stdlib/pull/8113)
-   [`e45fd64`](https://github.com/stdlib-js/stdlib/commit/e45fd643c455293c39224899a16bcb4f8ea9e3db) - update `ndarray` TypeScript declarations
-   [`3590e0f`](https://github.com/stdlib-js/stdlib/commit/3590e0f954650d8129ca31cd2cbf3c6c3cfc097f) - update `ndarray/iter` TypeScript declarations
-   [`4352654`](https://github.com/stdlib-js/stdlib/commit/43526545d5bc73d7f7620dc7cc85bb456e5f37f1) - update `ndarray/base` TypeScript declarations
-   [`e76eee3`](https://github.com/stdlib-js/stdlib/commit/e76eee36993ff476d8329e7b9a5131e29960ffc2) - update `ndarray/base/assert` TypeScript declarations
-   [`6f68eff`](https://github.com/stdlib-js/stdlib/commit/6f68effedeecde36720abe994269424b692d2663) - add `dtypeObjects` to namespace
-   [`57e97ae`](https://github.com/stdlib-js/stdlib/commit/57e97ae489b90d630a5f6789154eca2c92740bf9) - add `ndarray/base/dtype-objects`
-   [`45e2822`](https://github.com/stdlib-js/stdlib/commit/45e2822d8f257cfeb3911a40961ba6e95d437ed3) - add `dtypeEnums` to namespace
-   [`a263d70`](https://github.com/stdlib-js/stdlib/commit/a263d7026590a59eb0aba0c80b27df80733a4489) - add `ndarray/base/dtype-enums`
-   [`b141f04`](https://github.com/stdlib-js/stdlib/commit/b141f0413f4893571f82c746453d128174a26137) - add `dtypeStrings` to namespace
-   [`1c38368`](https://github.com/stdlib-js/stdlib/commit/1c383680d297a2b8b3dd12c0db0e40a6a796e1e4) - add `ndarray/base/dtype-strings`
-   [`ffe223b`](https://github.com/stdlib-js/stdlib/commit/ffe223b04476eb50c17cc7b94943ede80296aaa5) - add support for non-string data types
-   [`599cf73`](https://github.com/stdlib-js/stdlib/commit/599cf7317ccf5c97d7d110e0d38f4f7db14ad0d2) - add support for non-string data types
-   [`41fca83`](https://github.com/stdlib-js/stdlib/commit/41fca8339a466eed84400b23652fd60bd9c36e54) - add support for non-string data types
-   [`5a092db`](https://github.com/stdlib-js/stdlib/commit/5a092db317c571fc39eedfdf5f91cad01bf648ca) - add support for struct and DataType values
-   [`8526ef8`](https://github.com/stdlib-js/stdlib/commit/8526ef82af7ab10a98d22bd59796840cc81c22a4) - add support for non-string data types
-   [`8ae1c5e`](https://github.com/stdlib-js/stdlib/commit/8ae1c5e4a80d231ef27df9100efe5337f0be7e11) - add support for non-string data types
-   [`4b6bce8`](https://github.com/stdlib-js/stdlib/commit/4b6bce89254cfbbe7a008167ce7b4eccceaaea7e) - add support for non-string data types
-   [`55e56f0`](https://github.com/stdlib-js/stdlib/commit/55e56f0b239268c250b9e64d46f5914d24229e1b) - add support for non-string data types
-   [`a74c0e2`](https://github.com/stdlib-js/stdlib/commit/a74c0e2e7efd0b76b251d895f43d5c197512ba2b) - add support for non-string data types
-   [`6dd3bf6`](https://github.com/stdlib-js/stdlib/commit/6dd3bf6252e3808803c6a5ea00925247b592bd01) - add support for non-string data types
-   [`96ea877`](https://github.com/stdlib-js/stdlib/commit/96ea8778698f2979de10ac6d62d91b0d6bd65cae) - add support for struct and data type objects
-   [`25164a7`](https://github.com/stdlib-js/stdlib/commit/25164a7ae8ac5285255e2d8097f3e123d9db3a38) - add support for non-string data types
-   [`c6ce94c`](https://github.com/stdlib-js/stdlib/commit/c6ce94c5cf69a183cbe369a56411192d8d99abe1) - add support for non-string data types
-   [`360ed63`](https://github.com/stdlib-js/stdlib/commit/360ed63a0e83c2cc4261df2b6075e1cc2c8f5dec) - add support for non-string data tpes
-   [`b60d327`](https://github.com/stdlib-js/stdlib/commit/b60d327ae58661ce0eb20d503aca140c683f9406) - add support for non-string data types
-   [`8e7dc95`](https://github.com/stdlib-js/stdlib/commit/8e7dc9562192062ab1e016d45ba32b9c3592fe97) - add support for non-string data types
-   [`70dda4f`](https://github.com/stdlib-js/stdlib/commit/70dda4f47b6613531ee298231ea60630174f3dcc) - add support for non-string data types
-   [`06bd6e0`](https://github.com/stdlib-js/stdlib/commit/06bd6e03ba8aae02b35f9a4da6724d686cf34da4) - add support for non-string data types
-   [`be5553d`](https://github.com/stdlib-js/stdlib/commit/be5553d64471b61353e42499666ab50502ab136b) - add support for non-string data types
-   [`1908bae`](https://github.com/stdlib-js/stdlib/commit/1908bae6fe4852798ed12f620b59af50f762f2e5) - add support for `struct` and `DataType` dtype values
-   [`ae21126`](https://github.com/stdlib-js/stdlib/commit/ae2112615cd460c39161a41c32d18b7ab600c885) - add support for struct arrays
-   [`f660e38`](https://github.com/stdlib-js/stdlib/commit/f660e38225095ed8c07324924ff37098d6f96851) - add support for `struct` and `DataType` dtype values
-   [`fa26ede`](https://github.com/stdlib-js/stdlib/commit/fa26ede9709b9243a4c8032f0fdc8f37b8bf6053) - add support for struct arrays
-   [`8d28862`](https://github.com/stdlib-js/stdlib/commit/8d28862f79b21b726cd80d47f85c73cf6d2d2d5c) - add support for `struct` and `DataType` dtype values
-   [`af83db7`](https://github.com/stdlib-js/stdlib/commit/af83db75a1e8d88d239111fe08f323d6bcc4f016) - add support for `DataType` instances having a `Struct` value
-   [`fc43bac`](https://github.com/stdlib-js/stdlib/commit/fc43bac47c9c2419da27a568dce6d05e05dc904a) - add `isEqualDataType` to namespace
-   [`aa727fa`](https://github.com/stdlib-js/stdlib/commit/aa727fa586eed12d282eb46e49cdbd8e28e18712) - add `ndarray/base/assert/is-equal-data-type`
-   [`34a957c`](https://github.com/stdlib-js/stdlib/commit/34a957cac3f76bac1f00c5366802096b05c30e65) - add support for `DataType` instances
-   [`f89403b`](https://github.com/stdlib-js/stdlib/commit/f89403b0b93f16037e7a5c6aa7752efe9f7dd854) - add `isDataTypeObject` to namespace
-   [`c31794b`](https://github.com/stdlib-js/stdlib/commit/c31794b5f6f6c60db2c2f0f11ed274039db837a2) - add `ndarray/base/assert/is-data-type-object`
-   [`a814ceb`](https://github.com/stdlib-js/stdlib/commit/a814cebcda3422f9d2eebf58b57c955157c8422c) - add custom `valueOf` method
-   [`ba1c0f2`](https://github.com/stdlib-js/stdlib/commit/ba1c0f278e120cd42272fa2449bd13f045a469aa) - add `fillSlice` to namespace
-   [`f015917`](https://github.com/stdlib-js/stdlib/commit/f0159173d4db9e22bb1bd7c8b56c424b4d3e076e) - add `flattenBy` to namespace
-   [`8f440d7`](https://github.com/stdlib-js/stdlib/commit/8f440d7aeadc895a5a7a348e935389619d408a0e) - add `flatten` to namespace
-   [`c72e7c8`](https://github.com/stdlib-js/stdlib/commit/c72e7c87b41b3b9102a562928a43165e00b16f7b) - add `DataType` to namespace
-   [`8d411b1`](https://github.com/stdlib-js/stdlib/commit/8d411b127d3f42432f0fb1e91c7cccb7a61e848c) - add `ndarray/dtype-ctor`
-   [`44c2368`](https://github.com/stdlib-js/stdlib/commit/44c23684fef779a6e62dc18dd01192b192785a41) - add `ndarray/base/dtype-alignment`
-   [`6fe6a73`](https://github.com/stdlib-js/stdlib/commit/6fe6a7362f3e6cc18790ee1c4f7388cbce187cb3) - add `dtype` option support in `ndarray/flatten-by` [(#8094)](https://github.com/stdlib-js/stdlib/pull/8094)
-   [`0ed631d`](https://github.com/stdlib-js/stdlib/commit/0ed631d96dae3b796882c441f79505275afbc4c0) - add `dtype` option support in `ndarray/flatten` [(#8091)](https://github.com/stdlib-js/stdlib/pull/8091)
-   [`724283b`](https://github.com/stdlib-js/stdlib/commit/724283b0bc5d2eb8bf48491c954c6a119330c1f5) - add `ndarray/base/nullary-strided1d-dispatch-factory` [(#7828)](https://github.com/stdlib-js/stdlib/pull/7828)
-   [`c8652f3`](https://github.com/stdlib-js/stdlib/commit/c8652f3a3ca317179b46596787eb4db4966c154a) - add `ndarray/flatten-by` [(#8078)](https://github.com/stdlib-js/stdlib/pull/8078)
-   [`24c59ca`](https://github.com/stdlib-js/stdlib/commit/24c59ca8f9c70b81c705f4cd981dfd4816c29137) - add `broadcastArrayExceptDimensions` to namespace
-   [`0afeede`](https://github.com/stdlib-js/stdlib/commit/0afeedeeaff3c0d7f394b79125d633454fa7f9e3) - add `unaryAddonDispatch` to namespace
-   [`8917ae2`](https://github.com/stdlib-js/stdlib/commit/8917ae2818c6864d62edc83cc5b74013d6dfc672) - add `nullaryStrided1dDispatch` to namespace
-   [`4da672a`](https://github.com/stdlib-js/stdlib/commit/4da672aa92eaebdef7407e74663126c7c2db6d4a) - add `binaryReduceStrided1dDispatchFactory` to namespace
-   [`c611553`](https://github.com/stdlib-js/stdlib/commit/c611553443ef655ec5f0ed8ab9dbe983b7248af1) - add `binaryReduceStrided1dDispatch` to namespace
-   [`154866d`](https://github.com/stdlib-js/stdlib/commit/154866dc56a678fbc3d349cd8d2964fe2ef2301d) - add `binaryInputCastingDataType` to namespace
-   [`f2c44fb`](https://github.com/stdlib-js/stdlib/commit/f2c44fb0b3c470367bb3f4ff8aef32eaf72e58c3) - add `dtypes2enums` to namespace
-   [`882ff45`](https://github.com/stdlib-js/stdlib/commit/882ff45ea084b274ef5efe3e8eed537300162ba6) - add `ndarray/base/dtypes2enums`
-   [`cc715fa`](https://github.com/stdlib-js/stdlib/commit/cc715fa508b46f9bc8fbf516ce5185050adc4cf8) - add `ndarray/base/binary-reduce-strided1d-dispatch-factory` [(#7950)](https://github.com/stdlib-js/stdlib/pull/7950)
-   [`ce2a417`](https://github.com/stdlib-js/stdlib/commit/ce2a4171ac366e3023a240d01c154f8e9bfdfa5e) - add `ndarray/base/binary-reduce-strided1d-dispatch` [(#7908)](https://github.com/stdlib-js/stdlib/pull/7908)
-   [`17e89e8`](https://github.com/stdlib-js/stdlib/commit/17e89e85928ef1e38ad554975c62ea96c15c6c04) - generate loops for mostly safe casts
-   [`b18f473`](https://github.com/stdlib-js/stdlib/commit/b18f47378813b1a5dd0f4d669913c86cdd525ce4) - add `ndarray/base/unary-addon-dispatch`
-   [`cfe870b`](https://github.com/stdlib-js/stdlib/commit/cfe870b5ab3798377068aba5e239bf50f730f116) - add `ndarray/base/nullary-strided1d-dispatch` [(#7821)](https://github.com/stdlib-js/stdlib/pull/7821)
-   [`7944b3f`](https://github.com/stdlib-js/stdlib/commit/7944b3f8ddcaf5f073dd6f304c30d6f385f94d23) - add `ndarray/flatten` [(#8021)](https://github.com/stdlib-js/stdlib/pull/8021)
-   [`11c01f2`](https://github.com/stdlib-js/stdlib/commit/11c01f20be688370014f77248a2f6cf423dfbdc2) - add `flattenShape` to namespace
-   [`83e21a1`](https://github.com/stdlib-js/stdlib/commit/83e21a1df8d8a4eee47f055ee762ec048cc99364) - add `ndarray/base/flatten-shape`
-   [`266240f`](https://github.com/stdlib-js/stdlib/commit/266240fa85bf508e01e6583809a1cd49c229a8b2) - add `ndarray/base/binary-input-casting-dtype` [(#7904)](https://github.com/stdlib-js/stdlib/pull/7904)
-   [`4b805c3`](https://github.com/stdlib-js/stdlib/commit/4b805c31b957d75521e7d9ede972b0c6d85614ff) - add `ndarray/fill-slice` [(#7911)](https://github.com/stdlib-js/stdlib/pull/7911)
-   [`e74334e`](https://github.com/stdlib-js/stdlib/commit/e74334e2080a9956240f376147f5d072e63e7ca0) - add `ndarray/base/broadcast-array-except-dimensions` [(#7853)](https://github.com/stdlib-js/stdlib/pull/7853)
-   [`2bcc0ba`](https://github.com/stdlib-js/stdlib/commit/2bcc0ba8dc6a3eee179e5e556bf4171afd35d3cf) - add missing exports to `ndarray` namespaces
-   [`50b84b5`](https://github.com/stdlib-js/stdlib/commit/50b84b54ffdfc65c9c92498f51120ef3a363a69e) - add `ndarray/base/find` [(#7426)](https://github.com/stdlib-js/stdlib/pull/7426)
-   [`b7b141b`](https://github.com/stdlib-js/stdlib/commit/b7b141b93a4d030ce23c6ebe50264bd910e5fdf2) - add `ndarray/base/any-by` [(#7664)](https://github.com/stdlib-js/stdlib/pull/7664)
-   [`8e8e3a4`](https://github.com/stdlib-js/stdlib/commit/8e8e3a410a266afa887a1c9f9df7f98833bfa4ea) - add `ndarray/with` [(#7971)](https://github.com/stdlib-js/stdlib/pull/7971)
-   [`f043c89`](https://github.com/stdlib-js/stdlib/commit/f043c893ac0fe9392f7b764167899a482d84708e) - add `ndarray/base/nullary-strided1d` [(#7772)](https://github.com/stdlib-js/stdlib/pull/7772)
-   [`3174a3b`](https://github.com/stdlib-js/stdlib/commit/3174a3b0243e1976487cd1dea54decec9caaa3f8) - add `ndarray/base/any` [(#7640)](https://github.com/stdlib-js/stdlib/pull/7640)
-   [`c42febe`](https://github.com/stdlib-js/stdlib/commit/c42febe4bb7062771a68d869eff02b40e3644f6d) - add `ndarray/base/binary-reduce-strided1d` [(#7813)](https://github.com/stdlib-js/stdlib/pull/7813)
-   [`51e49b8`](https://github.com/stdlib-js/stdlib/commit/51e49b83cdb5c0d37d9e64864d6319655518dc25) - add `zip2views1d` to namespace
-   [`36f3f0c`](https://github.com/stdlib-js/stdlib/commit/36f3f0cdf92b3a63c67c9ed79a2b9f15855d3800) - add `ndarray/base/zip2views1d`
-   [`724d6be`](https://github.com/stdlib-js/stdlib/commit/724d6be1abb00700577700905dd847f6ab98812d) - add `array2ndarray` to namespace
-   [`485fd08`](https://github.com/stdlib-js/stdlib/commit/485fd086608ee3b2457da777a8a9d6f0dcd28d94) - add `ndarray/base/from-array`
-   [`76ea5a8`](https://github.com/stdlib-js/stdlib/commit/76ea5a8e8d964f78aa953ae4822345d3c1e3a6ae) - add missing tests to `ndarray/base/includes` [(#7304)](https://github.com/stdlib-js/stdlib/pull/7304)
-   [`f7c56f9`](https://github.com/stdlib-js/stdlib/commit/f7c56f9f6bdc0a64518d7ed0def31c9a3753b206) - add support for `float16`, `complex32`, `int64`, and `uint64` dtypes
-   [`d979fb3`](https://github.com/stdlib-js/stdlib/commit/d979fb33794fae5c14e2bbc78a77387ab8a407cb) - add support for `float16`, `complex32`, `int64`, and `uint64` dtypes
-   [`6ccfa0f`](https://github.com/stdlib-js/stdlib/commit/6ccfa0fe61914f7812d55608d963affdb4500b2d) - add support for `float16`, `complex32`, `int64`, and `uint64` dtypes
-   [`64309b8`](https://github.com/stdlib-js/stdlib/commit/64309b8af78e2bb0e1841552024626d4f403a3ab) - add support for `float16`, `complex32`, `int64`, and `uint64` dtypes
-   [`aa50d4a`](https://github.com/stdlib-js/stdlib/commit/aa50d4a9df711679416201559c4a0513281b874e) - add 16-bit data types
-   [`787d8da`](https://github.com/stdlib-js/stdlib/commit/787d8da9caf55181afa9e7d198f7622660397b7d) - add half-precision data types
-   [`9a4ffa0`](https://github.com/stdlib-js/stdlib/commit/9a4ffa071ed1a891b0520088ff8e6b5815142f20) - add half-precision complex data type
-   [`6540f29`](https://github.com/stdlib-js/stdlib/commit/6540f29cc83ec1fb172986f87e14730b5973e94f) - add support for 16-bit data types
-   [`1390cf3`](https://github.com/stdlib-js/stdlib/commit/1390cf3c36b931394e470c7ba4950399b249c5f9) - add `isDataTypeString` to namespace
-   [`0ef0986`](https://github.com/stdlib-js/stdlib/commit/0ef098649fc4c4d64d8b5c06316e0793d8974651) - add `ndarray/base/assert/is-data-type-string`
-   [`4115e86`](https://github.com/stdlib-js/stdlib/commit/4115e8662062db0f878fe9cf33293fbf308d352f) - rename alias from `unaryReduceStrided1dToStruct` to `unaryReduceStrided1dAssignStruct`
-   [`03299d1`](https://github.com/stdlib-js/stdlib/commit/03299d15a76284c8e22e357794686a837faefb7e) - add `ndarray/base/unary-reduce-strided1d-assign-struct`
-   [`636e9ba`](https://github.com/stdlib-js/stdlib/commit/636e9ba626fb59ebd2abe0fb5562fd34bca253d3) - add `unaryReduceStrided1dToStruct` to namespace
-   [`0f1545f`](https://github.com/stdlib-js/stdlib/commit/0f1545fc6d22ad051bdae2f081f26d1d56cc9538) - add package entry point
-   [`142e477`](https://github.com/stdlib-js/stdlib/commit/142e4774ab7acbd79e76ff5f9f6e0ae47f70dae4) - add `factory` function
-   [`a752e25`](https://github.com/stdlib-js/stdlib/commit/a752e25ef1735c0253d3d3feb95dda2d145d5f1e) - add main entry point
-   [`ba8eed7`](https://github.com/stdlib-js/stdlib/commit/ba8eed78f0ffcb83ba752cf3ee2a841e9cf1a4b6) - add remaining kernels
-   [`af25b04`](https://github.com/stdlib-js/stdlib/commit/af25b04f00af720af3890f850dc5ea972d3711bb) - add 6d blocked kernel
-   [`c401a2a`](https://github.com/stdlib-js/stdlib/commit/c401a2a226b4589bf127cbb5e26e131a4aa39581) - add 6d kernel
-   [`2b3907f`](https://github.com/stdlib-js/stdlib/commit/2b3907fa3f5e2653f42d6be9b3ec3786880f4833) - add 5d blocked kernel
-   [`4e16eb2`](https://github.com/stdlib-js/stdlib/commit/4e16eb22dfe611c8649d40888fa4f1404bd6d329) - add 5d kernel
-   [`266d60a`](https://github.com/stdlib-js/stdlib/commit/266d60a3ec0b6d234f231c61e196a0ba0712dc79) - add 4d blocked kernel
-   [`22397d6`](https://github.com/stdlib-js/stdlib/commit/22397d61d7a0fdb3ae820434f6c256d1bb03dd09) - add 4d kernel
-   [`9942682`](https://github.com/stdlib-js/stdlib/commit/9942682d6e7ac1ab8f3a31a5868e3f32e2273d8a) - add 3d blocked kernel
-   [`6f4f47e`](https://github.com/stdlib-js/stdlib/commit/6f4f47e6d22ce8f9ae965d82112d229e19c7ca1f) - add 3d kernel
-   [`e152a98`](https://github.com/stdlib-js/stdlib/commit/e152a988d68f191b128cf5344812f423daee8099) - add 2d blocked kernel
-   [`bd392dc`](https://github.com/stdlib-js/stdlib/commit/bd392dcc6062a41edb281b4f87b70dc5485b9491) - add nd kernel
-   [`4d30065`](https://github.com/stdlib-js/stdlib/commit/4d3006542bd1526d173c1d56833249b6a000bd62) - add 2d kernel
-   [`f65a6ef`](https://github.com/stdlib-js/stdlib/commit/f65a6ef86b94fee9ba3ae0e7c5848002c6a32c56) - add 1d kernel
-   [`c9b5f5e`](https://github.com/stdlib-js/stdlib/commit/c9b5f5ecac19ea4602086a9f7dbc9c34938fb13d) - add 0d kernel
-   [`b1f7e33`](https://github.com/stdlib-js/stdlib/commit/b1f7e33277d00292ca5b45de636eaf80b3d45c22) - add `ndarraylike2scalar` to namespace
-   [`7a8bc40`](https://github.com/stdlib-js/stdlib/commit/7a8bc400fc2e1dd6a5edabc750bb75f4f665c041) - add `ndarray/base/ndarraylike2scalar`
-   [`eac188f`](https://github.com/stdlib-js/stdlib/commit/eac188f4def9fa545e9e0cfcd5731a66337fcd1a) - add support for struct data types
-   [`99ecc69`](https://github.com/stdlib-js/stdlib/commit/99ecc6907e9c26dabe4dd8e8dfb3b08d10d622c3) - add `isStructDataType` to namespace
-   [`d20a2ea`](https://github.com/stdlib-js/stdlib/commit/d20a2ea2cba39ea485abb500861a1fdc2088a36c) - add `ndarray/base/assert/is-struct-data-type`
-   [`9a30157`](https://github.com/stdlib-js/stdlib/commit/9a3015754f96452f5f205d91338bbc92def20249) - add `unaryReduceStrided1dDispatchByFactory` to namespace
-   [`50ebfa6`](https://github.com/stdlib-js/stdlib/commit/50ebfa6340bddbb7627195e27bdf7ece3a6f1198) - add `unaryReduceStrided1dDispatchBy` to namespace
-   [`64103e2`](https://github.com/stdlib-js/stdlib/commit/64103e22a2cf0fcad5914d53885d09e311fef6ee) - add `ndarray/base/unary-reduce-strided1d-dispatch-by-factory`
-   [`34ed9af`](https://github.com/stdlib-js/stdlib/commit/34ed9af63e302a5f4a759c7ef9b4f048b3ef89d4) - add `ndarray/base/unary-reduce-strided1d-dispatch-by`
-   [`2460ce8`](https://github.com/stdlib-js/stdlib/commit/2460ce82935de6512ee0979cc3b3918924af5ae1) - add `unaryReduceStrided1dBy` to namespace
-   [`b228b5e`](https://github.com/stdlib-js/stdlib/commit/b228b5e89da183b38160c6cd6f9908a07918dd09) - add `ndarray/base/unary-reduce-strided1d-by` [(#7214)](https://github.com/stdlib-js/stdlib/pull/7214)
-   [`67e9602`](https://github.com/stdlib-js/stdlib/commit/67e9602131f6e714d98de70ce6809cd9d327b02f) - add `someBy` to namespace
-   [`cc66d3b`](https://github.com/stdlib-js/stdlib/commit/cc66d3b709812126709d2d6c8232ffc2dbd8b576) - add `ndarray/some-by` [(#7145)](https://github.com/stdlib-js/stdlib/pull/7145)
-   [`e05819a`](https://github.com/stdlib-js/stdlib/commit/e05819abfe0fbf982469653a85add02159e8b122) - add `someBy` to namespace
-   [`350203f`](https://github.com/stdlib-js/stdlib/commit/350203f7cb6419700b7b07e558b677fb177828f8) - add `ndarray/base/some-by` [(#7087)](https://github.com/stdlib-js/stdlib/pull/7087)
-   [`b933a8d`](https://github.com/stdlib-js/stdlib/commit/b933a8d4d5176d89e9efe541a65431275011a477) - add `countIf` to namespace
-   [`4e85371`](https://github.com/stdlib-js/stdlib/commit/4e853712ccdbcce3faf40291446fee3f9cfb3d7f) - add `ndarray/count-if`
-   [`4049106`](https://github.com/stdlib-js/stdlib/commit/40491061117827e6d9ce80b60c73fd3cc0859bb6) - add `countFalsy` to namespace
-   [`ef3824d`](https://github.com/stdlib-js/stdlib/commit/ef3824dbdf18a2c7b3b5b27fa1fa395f7bf5928c) - add `ndarray/count-falsy`
-   [`dd4efd1`](https://github.com/stdlib-js/stdlib/commit/dd4efd1b69de5ef91139000a1dfd70f35a75ed74) - add `countTruthy` to namespace
-   [`328b07e`](https://github.com/stdlib-js/stdlib/commit/328b07ed9a9ceb43694b093e9befd2e76bae6cfd) - add `ndarray/count-truthy`
-   [`ee2b159`](https://github.com/stdlib-js/stdlib/commit/ee2b159ed8a4f1396f8ca0b66f39d6d69326ac9a) - add `countIf` to namespace
-   [`e1f67f1`](https://github.com/stdlib-js/stdlib/commit/e1f67f1a48d2b596ea19b2dd8433d67a122cc0fc) - add `ndarray/base/count-if`
-   [`fe062d3`](https://github.com/stdlib-js/stdlib/commit/fe062d37148ed8c6f474fafb36904f01b5903156) - add `countFalsy` to namespace
-   [`6df26cb`](https://github.com/stdlib-js/stdlib/commit/6df26cb20720cc4d566f5667debe8c60cf706f8f) - add `ndarray/base/count-falsy`
-   [`737ae65`](https://github.com/stdlib-js/stdlib/commit/737ae657cece40efaf246fdc2a33e84bfa314fe3) - add `unaryReduceSubarrayBy` to namespace
-   [`6c567f0`](https://github.com/stdlib-js/stdlib/commit/6c567f0b8ae1c0987f30b08dc032dd0af800793d) - add `countTruthy` to namespace
-   [`63796c4`](https://github.com/stdlib-js/stdlib/commit/63796c4bc3bc0d3cef746b97ea92e286abbc78c7) - add `ndarray/base/count-truthy`
-   [`138cc36`](https://github.com/stdlib-js/stdlib/commit/138cc36c180a676fc4ae8b675d77d58db8f02f26) - add `Complex64Vector` to namespace
-   [`50dac78`](https://github.com/stdlib-js/stdlib/commit/50dac7824c40e9cf5c10b0ee576f44fba8b191a5) - add `ndarray/vector/complex64`
-   [`0431d21`](https://github.com/stdlib-js/stdlib/commit/0431d211467c0ebfa57547a5da66f598870bbf33) - add `Complex128Vector` to namespace
-   [`0183f29`](https://github.com/stdlib-js/stdlib/commit/0183f293bf9a127899492ad80a87394e8b18afc1) - add `ndarray/vector/complex128`
-   [`5149a37`](https://github.com/stdlib-js/stdlib/commit/5149a3789bf321b18b1636b838ab086175b6c2ca) - add `ndarray/base/unary-reduce-subarray-by` [(#7008)](https://github.com/stdlib-js/stdlib/pull/7008)
-   [`54dc71e`](https://github.com/stdlib-js/stdlib/commit/54dc71e0ff4a2b5661d48a1bdee584507f66373f) - add `every` and `includes` to namespace
-   [`2349a6e`](https://github.com/stdlib-js/stdlib/commit/2349a6edf849f8f7093a77bbdeb2fdd7d9955f89) - add `vector` to namespace
-   [`1ab9f58`](https://github.com/stdlib-js/stdlib/commit/1ab9f58bcd109f19afd9ab08212d69bfe9d32bbe) - add `ndarray/vector` namespace
-   [`c08c18d`](https://github.com/stdlib-js/stdlib/commit/c08c18d74faca63932755275c9f9bc08742f1fe6) - add `ndarray/vector/bool`
-   [`34aa089`](https://github.com/stdlib-js/stdlib/commit/34aa08963d038cffbee304f6142f10dadfbf3d74) - add `ndarray/vector/uint8c`
-   [`1456ea8`](https://github.com/stdlib-js/stdlib/commit/1456ea8d4f5a3519811261ebbaf4760600a4bc6e) - add `ndarray/vector/uint8`
-   [`f9923b3`](https://github.com/stdlib-js/stdlib/commit/f9923b3b975f3fe14767d24dbd696bc704da762c) - add `ndarray/vector/uint16`
-   [`b7c276b`](https://github.com/stdlib-js/stdlib/commit/b7c276b5d4e32dd0409afb946319d4581b8f6ff1) - add `ndarray/vector/uint32`
-   [`3e6bb9d`](https://github.com/stdlib-js/stdlib/commit/3e6bb9d2c5d0977b0e101d89d6db13772aabb17c) - add `ndarray/vector/int8`
-   [`ea3f7af`](https://github.com/stdlib-js/stdlib/commit/ea3f7afc1eed9b9d6c7964b8e984dd1e205bcd24) - add `ndarray/vector/int16`
-   [`031fecf`](https://github.com/stdlib-js/stdlib/commit/031fecf3ade6e37cf1cda50ea30303cd922310b3) - add `ndarray/vector/int32`
-   [`2501de9`](https://github.com/stdlib-js/stdlib/commit/2501de9d60e1239dc54568fff1c6ecdf2770e3fa) - add `ndarray/vector/float64`
-   [`e8064cd`](https://github.com/stdlib-js/stdlib/commit/e8064cdc716fc9381a143620ef291722dba49228) - add `ndarray/vector/float32`
-   [`b2cefbe`](https://github.com/stdlib-js/stdlib/commit/b2cefbe2b2192cb705b85c43ffac2f57ca782c42) - add custom `valueOf` method
-   [`848f226`](https://github.com/stdlib-js/stdlib/commit/848f226d45aad2d627453c8306ae192c75338ac3) - add `factory` method
-   [`916b907`](https://github.com/stdlib-js/stdlib/commit/916b9073d6cf82262233e835f9bbbaca26d685f0) - add `ndarray/vector/ctor`
-   [`9b0d852`](https://github.com/stdlib-js/stdlib/commit/9b0d8520418c2788d20d446b6a39471b6393a787) - add `loopOrder` to namespace
-   [`bdc9110`](https://github.com/stdlib-js/stdlib/commit/bdc91105259200e3ebb60aea16e918718301ce4b) - add `ndarray/base/loop-interchange-order`
-   [`e5ddc80`](https://github.com/stdlib-js/stdlib/commit/e5ddc80ad0e60653c61dfc8847ecc65dff6c69f2) - add `outputDataType` to namespace
-   [`5e7af03`](https://github.com/stdlib-js/stdlib/commit/5e7af03b8d27240b12f4fbf7bbad86ff57b64917) - add `ndarray/base/output-dtype`
-   [`1f3ebc8`](https://github.com/stdlib-js/stdlib/commit/1f3ebc857c1c4b98d4681867b0d738b572631bcd) - add `promoteDataTypes` to namespace
-   [`ec51b4f`](https://github.com/stdlib-js/stdlib/commit/ec51b4f38e6bb9a1ad1d6ee7a2d35d0516312e48) - add `ndarray/base/promote-dtypes`
-   [`556e832`](https://github.com/stdlib-js/stdlib/commit/556e832729f770a48692fc796fb4d5c9b4b5ae34) - add `unaryStrided1dDispatchFactory` to namespace
-   [`1133bce`](https://github.com/stdlib-js/stdlib/commit/1133bceaec004d01bf20932b6334529dc7a79648) - add `unaryStrided1dDispatch` to namespace
-   [`8905452`](https://github.com/stdlib-js/stdlib/commit/890545242b456f9e6b85d744993d4e7c97cd0ae7) - add `unaryStrided1d` to namespace
-   [`5c8cd3f`](https://github.com/stdlib-js/stdlib/commit/5c8cd3f6a140e0698ff623334c05951d34ecd6c3) - add `unaryReduceStrided1dDispatchFactory` to namespace
-   [`53a52e9`](https://github.com/stdlib-js/stdlib/commit/53a52e9a773b443e13f39798746b55727053d92e) - add `unaryReduceStrided1dDispatch` to namespace
-   [`d6b451d`](https://github.com/stdlib-js/stdlib/commit/d6b451d5777547244a171595c5f09cccfa4d8dd3) - add `unaryReduceStrided1d` to namespace
-   [`3355982`](https://github.com/stdlib-js/stdlib/commit/33559820f55c0e1477017d2c09b2426f52659e1f) - add `everyBy` to namespace
-   [`afc6368`](https://github.com/stdlib-js/stdlib/commit/afc6368796cba9bbfb9a0182251212248f0edea9) - add `binary` to namespace
-   [`9501636`](https://github.com/stdlib-js/stdlib/commit/9501636c0d9198393a7aaf9691407402e80faead) - add `binaryOutputDataType` to namespace
-   [`99449d7`](https://github.com/stdlib-js/stdlib/commit/99449d7fbbd16dbea7436b75153cbdb38099d03f) - add `ndarray/base/binary-output-dtype`
-   [`a95ac02`](https://github.com/stdlib-js/stdlib/commit/a95ac027b1e359e28c27929db51793cbb297cf52) - add package entry point
-   [`5358d7b`](https://github.com/stdlib-js/stdlib/commit/5358d7b9cd327ebbfa3cac61af5cd5684132ea88) - add nd accessors kernel
-   [`9d4bbdf`](https://github.com/stdlib-js/stdlib/commit/9d4bbdfd17d977eb6bc1429abd760abe9d436210) - add 3d blocked accessors kernel
-   [`8e5606b`](https://github.com/stdlib-js/stdlib/commit/8e5606b09d9969c198b4bf9f7aedd14eb003ff93) - add 4d blocked accessors kernel
-   [`83e4b14`](https://github.com/stdlib-js/stdlib/commit/83e4b14020459604d4ebc4ae8ff45c7ce24bd2f9) - add 5d blocked accessors kernel
-   [`b00bd71`](https://github.com/stdlib-js/stdlib/commit/b00bd7132b46a30f7650a883220006e7335c194d) - add 6d blocked accessors kernel
-   [`2e4f0bc`](https://github.com/stdlib-js/stdlib/commit/2e4f0bcddd78f39e692dcc52baeb0c4e5f054bde) - add 7d blocked accessors kernel
-   [`ef496b0`](https://github.com/stdlib-js/stdlib/commit/ef496b03e5e4d162a7e134fdff5097e8be8ec31d) - add 8d blocked accessors kernel
-   [`bcc4271`](https://github.com/stdlib-js/stdlib/commit/bcc427128fc6f2ef25d1c1a7ec46b772de84f8d0) - add 9d blocked accessors kernel
-   [`2792a62`](https://github.com/stdlib-js/stdlib/commit/2792a62c564bb67183e6c422eebd470f2c2d0387) - add 10d blocked accessors kernel
-   [`10f7656`](https://github.com/stdlib-js/stdlib/commit/10f76566fbc8135b21f5d957a6a5be20a5262d7e) - add 2d blocked accessors kernel
-   [`ab4f417`](https://github.com/stdlib-js/stdlib/commit/ab4f417df27d95b9f16ba8cb7cf01ecc55f75c58) - add 10d blocked kernel
-   [`5a37da9`](https://github.com/stdlib-js/stdlib/commit/5a37da9e140327674b12d58f310ebb61c6ebacba) - add 9d blocked kernel
-   [`907c8f4`](https://github.com/stdlib-js/stdlib/commit/907c8f4e128fa7e7abb9b6276ebb25db5ebf45e3) - add 8d blocked kernel
-   [`8500ee3`](https://github.com/stdlib-js/stdlib/commit/8500ee3ab7fead5be0c81a635e7378de658eed4e) - add 7d block kernel
-   [`8a2f7e2`](https://github.com/stdlib-js/stdlib/commit/8a2f7e29aba824e388fd12fdcde371d41c1eed0a) - add 6d blocked kernel
-   [`62bde63`](https://github.com/stdlib-js/stdlib/commit/62bde63d0d548122c2f5ea8d2f6391a8d0267dc6) - add 5d blocked kernel
-   [`e6dc6be`](https://github.com/stdlib-js/stdlib/commit/e6dc6be0a6b7ceef7e3ad03abdf38ae8c27cb752) - add 4d blocked kernel
-   [`e7f8179`](https://github.com/stdlib-js/stdlib/commit/e7f8179e4b8076402e87498ff55bf31a1b5daeca) - add 3d blocked kernel
-   [`ba6846b`](https://github.com/stdlib-js/stdlib/commit/ba6846b5a5b6b944f348bad07a1127cdd40da191) - add 2d blocked kernel
-   [`7010ff5`](https://github.com/stdlib-js/stdlib/commit/7010ff5c07472a02fa2cc68dae5ae3e9a96dd8cb) - add 10d accessors kernel
-   [`fdf57c8`](https://github.com/stdlib-js/stdlib/commit/fdf57c81c833a6db1c6540113bab326e47aee78a) - add 9d accessors kernel
-   [`c7aeb32`](https://github.com/stdlib-js/stdlib/commit/c7aeb32227e9aa7ad0551b95336532b589bfa12c) - add 8d accessors kernel
-   [`462ba1c`](https://github.com/stdlib-js/stdlib/commit/462ba1c49a1d8ab5105af53898bcc0424bdae5fd) - add 7d accessors kernel
-   [`4fe65c6`](https://github.com/stdlib-js/stdlib/commit/4fe65c64aa1882a49728b233ebeefd6cc821e920) - add 6d accessors kernel
-   [`964d21f`](https://github.com/stdlib-js/stdlib/commit/964d21f08ae155ea7409a3d6cb6a95eab1182bd8) - add 5d accessors kernel
-   [`d223b39`](https://github.com/stdlib-js/stdlib/commit/d223b3924044d55e09a530f6b141c7087f1fa364) - add 4d accessors kernel
-   [`12a9858`](https://github.com/stdlib-js/stdlib/commit/12a9858be8b89300b72ec80486a43564a97be05e) - add 3d accessors kernel
-   [`a18a916`](https://github.com/stdlib-js/stdlib/commit/a18a916546eb2c364be0a314a2caa291490f5561) - add 2d accessors kernel
-   [`18b91ff`](https://github.com/stdlib-js/stdlib/commit/18b91ffeee255d85ec8bf80c18f679711d71f9f0) - add 1d accessors kernel
-   [`cdac44a`](https://github.com/stdlib-js/stdlib/commit/cdac44a8150892bde67cc5e4e3823bdd175fda48) - add 0d accessors kernel
-   [`a9dd7d2`](https://github.com/stdlib-js/stdlib/commit/a9dd7d2da8dcb2a49f8ba1c87105714e4e89b45e) - add nd kernel
-   [`059e866`](https://github.com/stdlib-js/stdlib/commit/059e8663bd3b995bcfa611460b354ab70ba69c77) - add 10 kernel
-   [`3b7413a`](https://github.com/stdlib-js/stdlib/commit/3b7413a240746356763c5508797756f67b2f7f2f) - add 9d kernel
-   [`1372f84`](https://github.com/stdlib-js/stdlib/commit/1372f84c834e08501006ebc7e1b22fc5053d0779) - add 8d kernel
-   [`33822b7`](https://github.com/stdlib-js/stdlib/commit/33822b7385bff2697e3a6496f9874dc27793e70f) - add 7d kernel
-   [`b459438`](https://github.com/stdlib-js/stdlib/commit/b459438fae2ae7484e102639f737dd36ccf02fd8) - add 6d kernel
-   [`5ad453e`](https://github.com/stdlib-js/stdlib/commit/5ad453e52b68e90430abe40360443f52310de4c5) - add 5d kernel
-   [`2d4acfe`](https://github.com/stdlib-js/stdlib/commit/2d4acfe9dade003dce0c5a34d819956fe975ce09) - add 4d kernel
-   [`3c5c398`](https://github.com/stdlib-js/stdlib/commit/3c5c398099e4bd34b4f4e30661286d13b00102a2) - add 3d kernel
-   [`6ad8db8`](https://github.com/stdlib-js/stdlib/commit/6ad8db8af20aac64755f89d1142ea7290b435b87) - add 2d kernel
-   [`b55f6f7`](https://github.com/stdlib-js/stdlib/commit/b55f6f7ea07120361a6af7762631157ea20e7b93) - add `1d` kernel
-   [`4ebe3c8`](https://github.com/stdlib-js/stdlib/commit/4ebe3c8d9fe099b9b9daaa03459f52a21bbedd27) - add 0d kernel
-   [`b087d7b`](https://github.com/stdlib-js/stdlib/commit/b087d7b801c7cae56cb39587b295fb7433638405) - add support for enforcing traversal order
-   [`d1bc036`](https://github.com/stdlib-js/stdlib/commit/d1bc0365ded44eefb0073b8ae9bf582041b49be5) - add support for enforcing traversal order
-   [`aa7edbf`](https://github.com/stdlib-js/stdlib/commit/aa7edbf50d41cdea1f28b13537f2810fa84ef3c7) - add support for enforcing traversal order
-   [`19a94ba`](https://github.com/stdlib-js/stdlib/commit/19a94ba6becae6ee0d021a1ad11af0bfa6ffa116) - add `unaryInputCastingDataType` to namespace
-   [`c6195ff`](https://github.com/stdlib-js/stdlib/commit/c6195ff858e3ba8b90a0560dd0af753be76b5d44) - add `ndarray/base/unary-input-casting-dtype`
-   [`a127aaf`](https://github.com/stdlib-js/stdlib/commit/a127aaf3a0a12ec7f2ae62e5fbb2bed4d67f9794) - add support for accumulation and index policies
-   [`0cf010e`](https://github.com/stdlib-js/stdlib/commit/0cf010ebd42bc5e06c935c023e41d98a2571300d) - add accumulation input casting policy
-   [`d97a6dc`](https://github.com/stdlib-js/stdlib/commit/d97a6dce7cbaaeec6168a853a70038d49ca3bf9c) - add `isInputCastingPolicy` to namespace
-   [`76720ca`](https://github.com/stdlib-js/stdlib/commit/76720ca15cf2ab2362923073da524e6d1b882afb) - add `ndarray/base/assert/is-input-casting-policy`
-   [`edbd922`](https://github.com/stdlib-js/stdlib/commit/edbd9221b2d935e924f94052cc3c22c55c112173) - add `inputCastingPolicies` to namespace
-   [`a4c7f4f`](https://github.com/stdlib-js/stdlib/commit/a4c7f4f5eed4b028a397e11a40e2c0cf80517703) - add `ndarray/input-casting-policies`
-   [`38de753`](https://github.com/stdlib-js/stdlib/commit/38de753fb6f02cb74f8ba6f4dd23b8232c378565) - add logic supporting an accumulation policy
-   [`1bbc59f`](https://github.com/stdlib-js/stdlib/commit/1bbc59f31cd81f3058f6c568567acdbd8056526b) - add `isBooleanIndexDataType` to namespace
-   [`1281240`](https://github.com/stdlib-js/stdlib/commit/128124061f8609ef1a5eaec35e6872ee3e119671) - add `ndarray/base/assert/is-boolean-index-data-type`
-   [`13702c8`](https://github.com/stdlib-js/stdlib/commit/13702c885f2a27bc95d4d563ebd4ed27f10103cc) - add `isMaskIndexDataType` to namespace
-   [`0feae39`](https://github.com/stdlib-js/stdlib/commit/0feae395dfe2c602d11ce118387dbe9270b3a270) - add `ndarray/base/assert/is-mask-index-data-type`
-   [`9c59659`](https://github.com/stdlib-js/stdlib/commit/9c59659f08f6ce5e52a8ae97ed9840391832ac36) - add `isIntegerIndexDataType` to namespace
-   [`262df73`](https://github.com/stdlib-js/stdlib/commit/262df739241e51bd92e21d5cb9168dc71972fec4) - add `ndarray/base/assert/is-integer-index-data-type`
-   [`a61e5b4`](https://github.com/stdlib-js/stdlib/commit/a61e5b4d222cbb72e236f6293279edc87641eb91) - add `isIndexDataType` to namespace
-   [`bd8958d`](https://github.com/stdlib-js/stdlib/commit/bd8958d43f54be203ffa1f6665a51f782a4aca6d) - add `ndarray/base/assert/is-index-data-type`
-   [`06667ad`](https://github.com/stdlib-js/stdlib/commit/06667ad3af114bad67b73ec1e78352044612186e) - add accumulation and index data type policies
-   [`83b4397`](https://github.com/stdlib-js/stdlib/commit/83b4397ead81f62400301a333ada0882da688ee8) - add default `indexing` data type
-   [`a76c12c`](https://github.com/stdlib-js/stdlib/commit/a76c12c36a3ec2c34ca6d9798f7e72e42f6d0597) - add `indexing` data type kind
-   [`db7d60b`](https://github.com/stdlib-js/stdlib/commit/db7d60b388d19ab8a4b537ec3445f3181ef270b7) - add `ndarray/base/unary-strided1d-dispatch-factory`
-   [`3036ccc`](https://github.com/stdlib-js/stdlib/commit/3036cccd1db41f0093555d2b7c890bdbd6f07cdf) - add `ndarray/base/unary-strided1d-dispatch`
-   [`9c1e5c9`](https://github.com/stdlib-js/stdlib/commit/9c1e5c9b5b87643d31668a7a0b9c009413fa4c05) - add `ndarray/base/unary-reduce-strided1d-dispatch-factory`
-   [`a374c5a`](https://github.com/stdlib-js/stdlib/commit/a374c5a0a41ce15ea957d6fa92d0a6b7fe6baa1f) - add `ndarray/base/unary-reduce-strided1d-dispatch`
-   [`d389d89`](https://github.com/stdlib-js/stdlib/commit/d389d8905c302347394f2df9d9553b3d02d4c759) - add `ndarray/base/unary-strided1d`
-   [`00450cc`](https://github.com/stdlib-js/stdlib/commit/00450cc5a91760e1d2aba09bb942bb0a84bc9157) - add `ndarray/base/every-by` [(#6667)](https://github.com/stdlib-js/stdlib/pull/6667)
-   [`ca10e52`](https://github.com/stdlib-js/stdlib/commit/ca10e526a8d174acca07ea25631f3254a768690c) - add `ndarray/base/unary-reduce-strided1d`
-   [`a468fa8`](https://github.com/stdlib-js/stdlib/commit/a468fa85dd5a0bdf9bb98fd27fca221cac2cc465) - add `every`, `includes`, `unaryAccumulate`, and `unaryReduceSubarray` to namespace [(#6605)](https://github.com/stdlib-js/stdlib/pull/6605)
-   [`3f4de77`](https://github.com/stdlib-js/stdlib/commit/3f4de77d333dea3962dec5f53858a4a2db86bd63) - add `ndarray/includes`
-   [`2ec7da5`](https://github.com/stdlib-js/stdlib/commit/2ec7da5371c0e94eec75db9374206753367761fd) - add package entry point
-   [`7631d15`](https://github.com/stdlib-js/stdlib/commit/7631d157dbaa53d165e84335c1c656504387c22c) - add nd kernels
-   [`9eb7bd3`](https://github.com/stdlib-js/stdlib/commit/9eb7bd359a705daeb1d2541db398e00d9c639786) - add 9d kernels
-   [`175e813`](https://github.com/stdlib-js/stdlib/commit/175e813a98369656c2bc3c5e3dfcbd2a6a78d207) - add 8d kernels
-   [`f13f725`](https://github.com/stdlib-js/stdlib/commit/f13f725463374ee53253ff45610ec68600b4f01d) - add 7d kernels
-   [`6bdf8aa`](https://github.com/stdlib-js/stdlib/commit/6bdf8aaf476c44183ac333f9bab349ec5b23cde9) - add 6d kernels
-   [`c907d71`](https://github.com/stdlib-js/stdlib/commit/c907d7194df26fab41665ec031de26d9c4716a99) - add 5d kernels
-   [`dab4993`](https://github.com/stdlib-js/stdlib/commit/dab49934d6adb33a90ec6661027f638075a8fa7b) - add 4d kernels
-   [`999d496`](https://github.com/stdlib-js/stdlib/commit/999d4968b54b50e41f1e0e3420afb87729b85b02) - add 3d kernels
-   [`27cd3d9`](https://github.com/stdlib-js/stdlib/commit/27cd3d90b12b3f98c1032fb7130aceeb54ecc345) - add 2d kernels
-   [`9dec091`](https://github.com/stdlib-js/stdlib/commit/9dec091d45d3c7272fc74267588891207a2f9048) - add 1d kernels
-   [`8bb576b`](https://github.com/stdlib-js/stdlib/commit/8bb576b6d3f4f6421f2a0065f36c24a223b9803d) - add 10d kernels
-   [`1392a91`](https://github.com/stdlib-js/stdlib/commit/1392a91b60c42b10757a4a2b187b58e648f8de98) - add 0d kernels
-   [`998b3ba`](https://github.com/stdlib-js/stdlib/commit/998b3ba4e628e6d8564c6b33fe41925da2046b41) - add missing kernels to `ndarray/base/unary-reduce-subarray` [(#6421)](https://github.com/stdlib-js/stdlib/pull/6421)
-   [`2690141`](https://github.com/stdlib-js/stdlib/commit/26901419b6a9b93f8e55216b4137e4a08ae57d28) - add `ndarray/every`
-   [`935f698`](https://github.com/stdlib-js/stdlib/commit/935f698bd565928d3fc862dfdff14ab0e56aa478) - add initial implementation for `ndarray/base/unary-reduce-subarray`
-   [`d8f2acf`](https://github.com/stdlib-js/stdlib/commit/d8f2acf4d31d3da271e7d2074ffb40a6317c4a23) - update namespace TypeScript declarations [(#6337)](https://github.com/stdlib-js/stdlib/pull/6337)
-   [`1a18317`](https://github.com/stdlib-js/stdlib/commit/1a183174f05d99bf78be477639df489493c01e2b) - add `isScalarMostlySafeCompatible` to namespace
-   [`6003449`](https://github.com/stdlib-js/stdlib/commit/600344933e2836421aa15fb89d62e9a0a9266bd6) - add `ndarray/base/assert/is-scalar-mostly-safe-compatible`
-   [`41b3b21`](https://github.com/stdlib-js/stdlib/commit/41b3b214c891ac64926296439240e2bf5f85de3f) - add `fillBy` to namespace
-   [`da8a676`](https://github.com/stdlib-js/stdlib/commit/da8a676ef0097af7ad60e7379b52930e03d65c95) - update namespace TypeScript declarations [(#6315)](https://github.com/stdlib-js/stdlib/pull/6315)
-   [`e5d835c`](https://github.com/stdlib-js/stdlib/commit/e5d835cb9acbd4597f255246fecd52f024212fbb) - add `ndarray/fill-by`
-   [`5e275bf`](https://github.com/stdlib-js/stdlib/commit/5e275bf225e7ea1cb233caef5336a062463342cb) - add `fill` to namespace
-   [`f475f78`](https://github.com/stdlib-js/stdlib/commit/f475f7891aa4103a113c9569902311d3570a2751) - add `ndarray/fill`
-   [`282d01f`](https://github.com/stdlib-js/stdlib/commit/282d01f86247ea1b4c8a3345493b6dc8ec034517) - add `fillBy` to namespace
-   [`d29b55f`](https://github.com/stdlib-js/stdlib/commit/d29b55fd2f01608cf9cbff68eb5b6dad4ca1722b) - add `ndarray/base/fill-by`
-   [`08aeae7`](https://github.com/stdlib-js/stdlib/commit/08aeae7804a6c7b95d1b18e2001854bfa5d98a03) - add loop implementations
-   [`b71f305`](https://github.com/stdlib-js/stdlib/commit/b71f305ed0f5e7bd763adcc44c710c9f751e1f66) - add header files
-   [`3677e41`](https://github.com/stdlib-js/stdlib/commit/3677e411f8dad66192e35cc15290e551a5534d4c) - add dispatch implementation
-   [`af44236`](https://github.com/stdlib-js/stdlib/commit/af4423684f924575e9bedcb47348ab455b6db688) - add main header file
-   [`1c01e33`](https://github.com/stdlib-js/stdlib/commit/1c01e334f75f28a39e08b89fab0117add60e3664) - add macros header
-   [`608f79b`](https://github.com/stdlib-js/stdlib/commit/608f79be4c10e031e8cfb450561ced24eee221e3) - add 10d blocked macros
-   [`552d565`](https://github.com/stdlib-js/stdlib/commit/552d565db6cf90e962da92793af6ac7f00846bd4) - add 5d blocked macros
-   [`6f0da38`](https://github.com/stdlib-js/stdlib/commit/6f0da38194edf4a54349071f7b4704fde6059865) - add 6d blocked macros
-   [`74fe0a2`](https://github.com/stdlib-js/stdlib/commit/74fe0a292a06f08be392bb231b4e28df6c73672d) - add 7d blocked macros
-   [`03696ac`](https://github.com/stdlib-js/stdlib/commit/03696ac18aff30b250b446017ce04a92aad2e9d1) - add 8d blocked macros
-   [`3764601`](https://github.com/stdlib-js/stdlib/commit/3764601d1c8ce115e1a068e9ff103d2dc53b1e4e) - add 9d blocked macros
-   [`26395f5`](https://github.com/stdlib-js/stdlib/commit/26395f59c471187503619bdbd4339297012642b5) - add 4d blocked macros
-   [`28aa078`](https://github.com/stdlib-js/stdlib/commit/28aa0787076a7f280df934d2fb3350736f8355c0) - add 3d blocked macros
-   [`b611927`](https://github.com/stdlib-js/stdlib/commit/b6119272bb72f287656606032b38fdea3a89fcfb) - add n-d macros
-   [`4695983`](https://github.com/stdlib-js/stdlib/commit/4695983369ab642e91c9cbed641bbac291d90bed) - add 10d macros
-   [`44a361c`](https://github.com/stdlib-js/stdlib/commit/44a361c150864c56d06975a7d27368b49fe51766) - add 9d macros
-   [`f33e9ce`](https://github.com/stdlib-js/stdlib/commit/f33e9ce577867ade65c8f46049909931f4364663) - add 8d macros
-   [`1032827`](https://github.com/stdlib-js/stdlib/commit/1032827c6b8d735e596b586483ced0ab56c65733) - add 7d macros
-   [`375cc14`](https://github.com/stdlib-js/stdlib/commit/375cc1414897521d2a08cf68431e9d9b57057d51) - add 6d macros
-   [`ef5ac9c`](https://github.com/stdlib-js/stdlib/commit/ef5ac9c8be208e28126ca44197cf6eaf7022d343) - add 5d macros
-   [`fb74648`](https://github.com/stdlib-js/stdlib/commit/fb74648f427a15f27765c46130aadb64a432f0b4) - add 4d macros
-   [`92b4704`](https://github.com/stdlib-js/stdlib/commit/92b47045fe2b3d36a2a1ea802411b2c9bff221f9) - add 3d macros
-   [`6126c56`](https://github.com/stdlib-js/stdlib/commit/6126c560ec19909e26ea9182b09e362805dcdad1) - add 2d blocked macros
-   [`3609a6b`](https://github.com/stdlib-js/stdlib/commit/3609a6beacc5cecaad7b9906ee796c4897801892) - add 2d macros
-   [`30a9f4d`](https://github.com/stdlib-js/stdlib/commit/30a9f4d177d487dd6211707a47a4197a736d24f0) - add 1d macros
-   [`4194f20`](https://github.com/stdlib-js/stdlib/commit/4194f20366c7ad8ae0121a9e5cd1821f8edaaa6f) - add header for dispatch function
-   [`5c412d3`](https://github.com/stdlib-js/stdlib/commit/5c412d3fbf47959a6b7d386fcb319dad664ddbde) - add constant macros
-   [`f0dc809`](https://github.com/stdlib-js/stdlib/commit/f0dc80912cc1ad7ab94f05a90704e96c75aa69fc) - add typedefs
-   [`242e3a9`](https://github.com/stdlib-js/stdlib/commit/242e3a9378662d968b32e65e5e15f0c545b79b7d) - add dispatch object header
-   [`9f517d8`](https://github.com/stdlib-js/stdlib/commit/9f517d8d5d18593c7a60d0fb4d0b0fe51f7087d0) - add header files for internal C utilities
-   [`7a58757`](https://github.com/stdlib-js/stdlib/commit/7a587578700738d61b0beddb311c967a8bf4c0f7) - add internal C utilities
-   [`4b2a5de`](https://github.com/stdlib-js/stdlib/commit/4b2a5de6d1d42c0ab318f71d77af2ffa1b86b1fc) - add implementation for `ndarray/base/every`
-   [`2f0aa48`](https://github.com/stdlib-js/stdlib/commit/2f0aa48ef6d561779d4bd4c4a54fe00a5a26c0e1) - update namespace TypeScript declarations [(#5436)](https://github.com/stdlib-js/stdlib/pull/5436)
-   [`c1b6794`](https://github.com/stdlib-js/stdlib/commit/c1b6794e36255d7df6795f5f5f4d3e493165f397) - add `isOutputDataTypePolicy` to namespace
-   [`9cabe87`](https://github.com/stdlib-js/stdlib/commit/9cabe87a0ce5401967f41d91dc4479a722ba3288) - add `ndarray/base/assert/is-output-data-type-policy`
-   [`f230249`](https://github.com/stdlib-js/stdlib/commit/f23024908c1d43ff5c2a8402a53cad2ff1054366) - add support for `_and_generic` data type policies
-   [`2b8c0d7`](https://github.com/stdlib-js/stdlib/commit/2b8c0d7579975a2fffdcf8cd8607d93ab8fe5658) - add policies which support returning a \"generic\" data type
-   [`f75dcc2`](https://github.com/stdlib-js/stdlib/commit/f75dcc2318bdfb56f5372ea81683a0be2b26b7e9) - enable completed macros
-   [`9f59d85`](https://github.com/stdlib-js/stdlib/commit/9f59d859b51df15f67ab19ee6b1b52c386c52a8c) - add dispatcher
-   [`665d4fe`](https://github.com/stdlib-js/stdlib/commit/665d4fef52207ace1795cbcd226f4eccfd0b54e8) - add 3d accumulation macros
-   [`05201fc`](https://github.com/stdlib-js/stdlib/commit/05201fc38530d538e5e6a6124d7406a9720e51f5) - add macros for 2d accumulation
-   [`e3e0b26`](https://github.com/stdlib-js/stdlib/commit/e3e0b26c6cee0ceaef93c85895ad65e3178399db) - add header file
-   [`4ccc539`](https://github.com/stdlib-js/stdlib/commit/4ccc5395a330137ccb62cfdd9e59035beb79c948) - add header file
-   [`963a710`](https://github.com/stdlib-js/stdlib/commit/963a7106b0f2b895403ce28a6d384c2f0f80eae6) - add header files
-   [`629d388`](https://github.com/stdlib-js/stdlib/commit/629d388f7cfee9c1d539c89ab0a401e5496074b2) - add headers for internal utilities
-   [`9055997`](https://github.com/stdlib-js/stdlib/commit/90559976d2b8f3b825ad434dfdae86f8505a876f) - add internal utilities
-   [`e661213`](https://github.com/stdlib-js/stdlib/commit/e66121352ef767cdb87d19e938b1eccf7970fa3a) - update namespace TypeScript declarations [(#4706)](https://github.com/stdlib-js/stdlib/pull/4706)
-   [`741b6f1`](https://github.com/stdlib-js/stdlib/commit/741b6f1df8ce11e77fb22c279cee6bbae3323176) - add `spreadDimensions` to namespace
-   [`3767255`](https://github.com/stdlib-js/stdlib/commit/3767255c7cfe85f09cea5c007e21297cd628245d) - add `ndarray/base/spread-dimensions`
-   [`a94dcea`](https://github.com/stdlib-js/stdlib/commit/a94dceaa9469c774ee4622567e4c15a15e215bcf) - add `isColumnMajorString` to namespace
-   [`76872c7`](https://github.com/stdlib-js/stdlib/commit/76872c76f1c655afe5e87d9d894be37f6a07c08b) - add `ndarray/base/assert/is-column-major-string`
-   [`5e1be08`](https://github.com/stdlib-js/stdlib/commit/5e1be08ff661fb981dc4a91c2e9d37d7396327f5) - add `isRowMajorString` to namespace
-   [`8cce31a`](https://github.com/stdlib-js/stdlib/commit/8cce31aadb16c58d167e89b6b9f8483d9314715f) - add `ndarray/base/assert/is-row-major-string`
-   [`908239e`](https://github.com/stdlib-js/stdlib/commit/908239e7cc6b4b3e260d0cc1f5aebb9af35d83c6) - add `toUniqueNormalizedIndices` to namespace
-   [`494a92b`](https://github.com/stdlib-js/stdlib/commit/494a92bf8a9fba830cbffcc7017097fae36dd73b) - add `ndarray/base/to-unique-normalized-indices`
-   [`524e854`](https://github.com/stdlib-js/stdlib/commit/524e854202862d5b37d66470d719fac1270e33c1) - add `toNormalizedIndices` to namespace
-   [`9f1d586`](https://github.com/stdlib-js/stdlib/commit/9f1d586a2c8d619deb5c6c6334e1c0fadb452075) - add `ndarray/base/to-normalized-indices`
-   [`7bb4167`](https://github.com/stdlib-js/stdlib/commit/7bb4167cb5017f6ab6a1f4018bd1e0b28f57eb44) - add `normalizeIndices` to namespace
-   [`8615f56`](https://github.com/stdlib-js/stdlib/commit/8615f568459d831a04b78034ec5141567f13d1d9) - add `ndarray/base/normalize-indices`
-   [`cc6f711`](https://github.com/stdlib-js/stdlib/commit/cc6f7116815dd33f196292a66017b832b6ff0e30) - add main entry point
-   [`c90c354`](https://github.com/stdlib-js/stdlib/commit/c90c354affab090f1c91ce1401dcf3acf8320fbe) - add an n-d accessors accumulator
-   [`064a8f9`](https://github.com/stdlib-js/stdlib/commit/064a8f9fdcc19b02659a44db6dd05b3d5b32a7b3) - add an n-d accumulator
-   [`2d93dfb`](https://github.com/stdlib-js/stdlib/commit/2d93dfbfa7953c84fd9b03bda5df082b59b309e3) - add 9d blocked accessors accumulator
-   [`fdc3131`](https://github.com/stdlib-js/stdlib/commit/fdc3131072c2b6c0804092cb8df9fc2860e01021) - add 9d blocked accumulator
-   [`ea6b38c`](https://github.com/stdlib-js/stdlib/commit/ea6b38c252925110fa3240f8c9cab2aac7d4d0f4) - add 9d accessors accumulators
-   [`3c51978`](https://github.com/stdlib-js/stdlib/commit/3c5197834ef9003436d9a6a2e65827649a28e97d) - add 9d accumulator
-   [`24c8a3a`](https://github.com/stdlib-js/stdlib/commit/24c8a3a234cc9ba047815f21d4c994bf85989494) - add 8d blocked accessors accumulator
-   [`e320953`](https://github.com/stdlib-js/stdlib/commit/e32095351dc5560b67c30e4d1e00282279a04edf) - add 8d blocked accumulator
-   [`a995be8`](https://github.com/stdlib-js/stdlib/commit/a995be8e3cb2c9a80442ed24056abee15a21a4f4) - add 8d accessors accumulator
-   [`0a6350e`](https://github.com/stdlib-js/stdlib/commit/0a6350e19d048ce3df15fcba526ad4572089e97d) - add 8d accumulator
-   [`fe22938`](https://github.com/stdlib-js/stdlib/commit/fe2293857a27ba412cd1bfc7f757ec8b7ab78643) - add 7d blocked accessors accumulator
-   [`1617255`](https://github.com/stdlib-js/stdlib/commit/1617255739ae2282d166b237c38b05f38303c9b4) - add 7d blocked accumulator
-   [`627699c`](https://github.com/stdlib-js/stdlib/commit/627699ceb1abe555d9fa6320373c239750e82a9c) - add 7d accessors accumulator
-   [`39f87db`](https://github.com/stdlib-js/stdlib/commit/39f87db060078addf749b53326670548e02eb34b) - add 7d accumulator
-   [`c02cc5e`](https://github.com/stdlib-js/stdlib/commit/c02cc5ec7f4834b968878c80df04e6cd5390bc6c) - add 6d blocked accessors accumulator
-   [`79a6c7c`](https://github.com/stdlib-js/stdlib/commit/79a6c7cc87aa714c9b9e900d532cc44906088743) - add 6d blocked accumulator
-   [`70d0d2a`](https://github.com/stdlib-js/stdlib/commit/70d0d2aa36f0a3d430aaaf37e018c3b54fec7bb1) - add 6d accessors accumulator
-   [`3e0c232`](https://github.com/stdlib-js/stdlib/commit/3e0c2323b5d09296cda154271dc0a775deb4bb61) - add 6d accumulator
-   [`42e1358`](https://github.com/stdlib-js/stdlib/commit/42e13587ea8c874482ccd9d054914e7853c868e3) - add 5d blocked accessors accumulator
-   [`828a6a6`](https://github.com/stdlib-js/stdlib/commit/828a6a659015cd0187b8b85a3a83105d2f50807c) - add 5d blocked accumulator
-   [`298fb43`](https://github.com/stdlib-js/stdlib/commit/298fb438f7996eaef6ffb9069057b524d17c4a23) - add 5d accessors accumulator
-   [`9678ff8`](https://github.com/stdlib-js/stdlib/commit/9678ff84f0823d1272b893c7c638d6b014b17523) - add 5d accumulator
-   [`ace6b17`](https://github.com/stdlib-js/stdlib/commit/ace6b177e8e4ba85b47c6c3fae39540b70609e0c) - add 4d blocked accessors accumulator
-   [`c686569`](https://github.com/stdlib-js/stdlib/commit/c68656944c4ff05c3cdcd6ff8f084354b207d86a) - add 4d blocked accumulator
-   [`afe0d98`](https://github.com/stdlib-js/stdlib/commit/afe0d98c95b5ed839049014e161f368d81d6852f) - add 4d accessors accumulator
-   [`714ab64`](https://github.com/stdlib-js/stdlib/commit/714ab64dcbc8911f317ffc4e3b315b1c48192eb6) - add 4d accumulator
-   [`062be58`](https://github.com/stdlib-js/stdlib/commit/062be5859727da44f5af9d38cde6de39f61b51f7) - add 3d blocked accessors accumulator
-   [`a78f2b1`](https://github.com/stdlib-js/stdlib/commit/a78f2b162c32840702e0b02e8d730ae1b568ae97) - add 3d blocked accumulator
-   [`ea33936`](https://github.com/stdlib-js/stdlib/commit/ea339369e379fd22a635e1e11c7e9412a4385528) - add 3d accessors accumulator
-   [`33036b0`](https://github.com/stdlib-js/stdlib/commit/33036b038cecaa5b98e1b4793d41077cc9168513) - add 3d accumulator
-   [`45fe885`](https://github.com/stdlib-js/stdlib/commit/45fe885cc5f595cf68804bf605f5dc4fdc5a3580) - add 2d blocked accessors accumulator
-   [`4c080fd`](https://github.com/stdlib-js/stdlib/commit/4c080fd599fdff49cade83dbd29d6b75f862c7bb) - add 2d blocked accumulator
-   [`caf7397`](https://github.com/stdlib-js/stdlib/commit/caf7397f94553933295586c183275201e7df96e7) - add 2d accessors accumulator
-   [`1a5172d`](https://github.com/stdlib-js/stdlib/commit/1a5172d9de881e97d4300b022201a154eb1e0ca0) - add 2d accumulator
-   [`74d9fef`](https://github.com/stdlib-js/stdlib/commit/74d9fefaff44947b314862a3574857e0cdb7ab03) - add 1d accessors accumulator
-   [`2d97fb5`](https://github.com/stdlib-js/stdlib/commit/2d97fb548f0d0c7722bc1d4c540b352b203ff236) - add 1d accumulator
-   [`db61fca`](https://github.com/stdlib-js/stdlib/commit/db61fcae67ae7bb23ac2b9ce0084eb1f67b18cf6) - add 10d blocked accessor accumulator
-   [`8bc84b3`](https://github.com/stdlib-js/stdlib/commit/8bc84b33f635d90af7c2da209bcf6fb4fce0e15f) - add 10d blocked accumulator
-   [`b516586`](https://github.com/stdlib-js/stdlib/commit/b51658624b80eb39eddeb5d752b781f77a2c3b5a) - add 10d accessors accumulator
-   [`f36a0ab`](https://github.com/stdlib-js/stdlib/commit/f36a0ab4aaa1cdf08748fcde1339fe41b335eca2) - add 10d accumulator
-   [`7601be7`](https://github.com/stdlib-js/stdlib/commit/7601be773588756a38c537b4dbc48f1ae4d2c90a) - add 0d accessor accumulator
-   [`a049375`](https://github.com/stdlib-js/stdlib/commit/a04937599dfcc1cb4dbd1c3998748f8fd72e7610) - add 0d accumulator
-   [`33b46cb`](https://github.com/stdlib-js/stdlib/commit/33b46cbab14e25a72a7464d6d923f09a56ee0d44) - update namespace TypeScript declarations [(#4426)](https://github.com/stdlib-js/stdlib/pull/4426)
-   [`259b682`](https://github.com/stdlib-js/stdlib/commit/259b682b2fb67d03e2987ca02b57d0cbc631ae8e) - add support for specifying an array index cache and add support for linear indexing
-   [`1ddeba9`](https://github.com/stdlib-js/stdlib/commit/1ddeba98295bb53fb8098d1016f0de4b7f544e96) - add `scalar2ndarrayLike` to namespace
-   [`b2dcaa0`](https://github.com/stdlib-js/stdlib/commit/b2dcaa0d97eeb11585ab4cae5b7c319308e6b3c2) - add `ndarray/base/from-scalar-like`
-   [`25d8240`](https://github.com/stdlib-js/stdlib/commit/25d8240f51b27bd0ee85ca3ef70c89fd3778b902) - update namespace TypeScript declarations [(#4363)](https://github.com/stdlib-js/stdlib/pull/4363)
-   [`44547ea`](https://github.com/stdlib-js/stdlib/commit/44547ead986e505d5fdffac47d44cd1d18480f8c) - add `ndarray2fancy` to namespace
-   [`3f35e51`](https://github.com/stdlib-js/stdlib/commit/3f35e518a65e0cce1a8bcaf0ef6e4d45c08afc59) - add `forEach` to namespace
-   [`413827b`](https://github.com/stdlib-js/stdlib/commit/413827b397945f584daa5b2b2380e36d2d833ac3) - add `ndindex` to namespace
-   [`4d1bbcd`](https://github.com/stdlib-js/stdlib/commit/4d1bbcd8bb4bc13bb77f7fcda7d7701ebadf765d) - add types for static methods
-   [`0c85b4d`](https://github.com/stdlib-js/stdlib/commit/0c85b4d64aed91d8119330dd7aaa27fbc3629413) - add `ndarray/index`
-   [`ac735b1`](https://github.com/stdlib-js/stdlib/commit/ac735b1ee32aa14c3760551c3f9a4acf3843fd76) - add `ndarray/for-each` [(#3926)](https://github.com/stdlib-js/stdlib/pull/3926)
-   [`323e4e5`](https://github.com/stdlib-js/stdlib/commit/323e4e5e0f1af8130e8a6462abf619999c955f88) - update namespace TypeScript declarations [(#3977)](https://github.com/stdlib-js/stdlib/pull/3977)
-   [`9d912a3`](https://github.com/stdlib-js/stdlib/commit/9d912a3e992cb9c5fe272a3aecc55293efbc0647) - add `ndarray2json` to namespace
-   [`ae80da2`](https://github.com/stdlib-js/stdlib/commit/ae80da29fdbfd1be7541df6607715b77b06f1019) - add `ndarray/to-json`
-   [`58e795d`](https://github.com/stdlib-js/stdlib/commit/58e795db467b7bd1d3dc6c5847f91a97fed2ccff) - update namespace TypeScript declarations [(#3937)](https://github.com/stdlib-js/stdlib/pull/3937)
-   [`fb1ca76`](https://github.com/stdlib-js/stdlib/commit/fb1ca76ccf2f324c45b24411aa3fd1088a7a7b6e) - add `ndarray/to-fancy`
-   [`1a202e3`](https://github.com/stdlib-js/stdlib/commit/1a202e3605b10cd01bf9654f8356c72c5c8a8186) - update namespace TypeScript declarations [(#3916)](https://github.com/stdlib-js/stdlib/pull/3916)
-   [`14427c7`](https://github.com/stdlib-js/stdlib/commit/14427c79bc62f82b16cbadc9d34749901e48d105) - add `fill`, `map`, and `toReversed` to namespace
-   [`a0d6619`](https://github.com/stdlib-js/stdlib/commit/a0d66193409576538d0f16aa89cbaeedec7898be) - add `minSignedIntegerDataType` and `minUnsignedIntegerDataType` to namespace
-   [`97e8c1a`](https://github.com/stdlib-js/stdlib/commit/97e8c1aff4f7c1a3b0946d15354a926d82e2120a) - add `ndarray/base/min-unsigned-integer-dtype`
-   [`c3bffe5`](https://github.com/stdlib-js/stdlib/commit/c3bffe513318480e2ce4645bb05895df8148ee1e) - add `ndarray/base/min-signed-integer-dtype`
-   [`dbfd8f5`](https://github.com/stdlib-js/stdlib/commit/dbfd8f5c81d11be2142ebfc4f2f0bb0316ba7478) - add `filterMap` to namespace
-   [`6ff153f`](https://github.com/stdlib-js/stdlib/commit/6ff153f9023cffac527b3243489e6413e989e940) - add `ndarray/filter-map`
-   [`cbc4d3f`](https://github.com/stdlib-js/stdlib/commit/cbc4d3f7514b7213cad4f9d2ca5d916e13eeffa5) - add `reject` to namespace
-   [`43ccbfb`](https://github.com/stdlib-js/stdlib/commit/43ccbfbf9cd0ffcdd92fbe6ae0cc60db4f46ea6e) - add `ndarray/reject`
-   [`831de1b`](https://github.com/stdlib-js/stdlib/commit/831de1b4ba21cda245c073a5412bf1a2e9d7598d) - add `map` and `filter` to namespace
-   [`d481f26`](https://github.com/stdlib-js/stdlib/commit/d481f264f68deee3497bf73480c2c88efc3a725f) - add `ndarray/filter`
-   [`3ea906b`](https://github.com/stdlib-js/stdlib/commit/3ea906bb64f93b4d323bc91f99a176d2729a2cc9) - add `ndarray/map` [(#3314)](https://github.com/stdlib-js/stdlib/pull/3314)
-   [`8b1548f`](https://github.com/stdlib-js/stdlib/commit/8b1548fb45c1ff131f5edac20cb984344a2d28ec) - update namespace TypeScript declarations [(#3190)](https://github.com/stdlib-js/stdlib/pull/3190)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`b2f66e9`](https://github.com/stdlib-js/stdlib/commit/b2f66e9b5dde7a2a858d27dfd27bd9ec490c9b56) - ensure correct order is returned and fix heading [(#12217)](https://github.com/stdlib-js/stdlib/pull/12217)
-   [`62d6dcc`](https://github.com/stdlib-js/stdlib/commit/62d6dcc0bd4c36e07c629811ab23831bfe65bf7a) - avoid duplicate validation overhead and fix default order resolution
-   [`0a917be`](https://github.com/stdlib-js/stdlib/commit/0a917be06f551443b9182813d5110711eefffae9) - fallback to default order when computing strides
-   [`1044235`](https://github.com/stdlib-js/stdlib/commit/1044235dd87754267232ac808add6c4bc30b064e) - fallback to default order upon ambiguous input
-   [`4182122`](https://github.com/stdlib-js/stdlib/commit/4182122a377c6211171301c36c0a016680ba791c) - ensure support for \"generic\" dtypes
-   [`260d472`](https://github.com/stdlib-js/stdlib/commit/260d47287939928b367d40fea78f8c71af25231b) - ensure support for \"generic\" dtypes
-   [`8516750`](https://github.com/stdlib-js/stdlib/commit/851675024a46ddac355e48493759d1e793a1de8a) - add missing suffix wrappers [(#11904)](https://github.com/stdlib-js/stdlib/pull/11904)
-   [`aab9a13`](https://github.com/stdlib-js/stdlib/commit/aab9a1327da0e6143b0548a9d47c08d1947ddb58) - remove assertion
-   [`b7f85c2`](https://github.com/stdlib-js/stdlib/commit/b7f85c29d4147a1c0194329881eb07ef695ddaee) - use correct validation package
-   [`5795b39`](https://github.com/stdlib-js/stdlib/commit/5795b39e0f0f1d7ccae3ea1ed43809b7ff78b77d) - determine layout based on physical layout
-   [`c20c5d6`](https://github.com/stdlib-js/stdlib/commit/c20c5d602a0f897e86d7fbd83180fec84c535984) - determine layout based on physical layout
-   [`e47ee45`](https://github.com/stdlib-js/stdlib/commit/e47ee4551cf19ad584361fb80c9eed84ff9ea792) - resolve bugs, docs, and JSDoc type errors [(#11337)](https://github.com/stdlib-js/stdlib/pull/11337)
-   [`d4710cd`](https://github.com/stdlib-js/stdlib/commit/d4710cd4279abf2e1e8383ce0e1bfbfadf4b609a) - improve type specificity with overloads
-   [`762f410`](https://github.com/stdlib-js/stdlib/commit/762f410098b29afa3823ab1191553101db0dcead) - correct grammar in ndarray type test comments [(#11154)](https://github.com/stdlib-js/stdlib/pull/11154)
-   [`ec6b646`](https://github.com/stdlib-js/stdlib/commit/ec6b64660490ae835e6991f53d1fb3db9985d499) - ensure support for \"generic\" ndarrays
-   [`0b89951`](https://github.com/stdlib-js/stdlib/commit/0b89951e22829e302f05d948ac8391d6300a39ea) - serialize the data type to a string and add comment
-   [`ebd5886`](https://github.com/stdlib-js/stdlib/commit/ebd5886f97aef9dad8daf7df0d850882a767ca6b) - preserve formatting of original string serialization and rename internal files
-   [`eab49ad`](https://github.com/stdlib-js/stdlib/commit/eab49ad435f6080ec28a8fbb75de4d9520bdd7e4) - ensure support for elements which are null or undefined
-   [`f10a6aa`](https://github.com/stdlib-js/stdlib/commit/f10a6aaf98c37bb630ac75e1a50dd0bd4a0eb417) - ensure unique indices
-   [`11cc2cf`](https://github.com/stdlib-js/stdlib/commit/11cc2cf8869a4b6ebf48545d5678eda25513529e) - use ndarray assertion utility
-   [`6c43167`](https://github.com/stdlib-js/stdlib/commit/6c4316733d615b06d301eec89c377838a6b56dd8) - resolve normalized data type
-   [`c1ac155`](https://github.com/stdlib-js/stdlib/commit/c1ac155e7e751a72a868ebae2f4667c338f834bd) - update return type
-   [`a0191a5`](https://github.com/stdlib-js/stdlib/commit/a0191a5c95f5f40d8247e1e5679812aef0d81b1c) - ensure sentinel value is passed through
-   [`519b1d3`](https://github.com/stdlib-js/stdlib/commit/519b1d3f8c95f09c8f173083ed52ea0b051b7140) - improve type specificity
-   [`01ab290`](https://github.com/stdlib-js/stdlib/commit/01ab29036205f4a0507133c1a4a7fd429bb7bd9e) - rename import in `ndarray/base/unary-strided1d-dispatch` to resolve conflict [(#9010)](https://github.com/stdlib-js/stdlib/pull/9010)
-   [`83a01e7`](https://github.com/stdlib-js/stdlib/commit/83a01e723e9037a2c402c1e60b54bc678ef27078) - enforce mostly-safe casting
-   [`e33ce98`](https://github.com/stdlib-js/stdlib/commit/e33ce98738a5fb62a81d17dbcd8b1b2606c6f208) - enforce mostly-safe casting
-   [`97fb507`](https://github.com/stdlib-js/stdlib/commit/97fb507addda8bf32be3a3f376d387e528672149) - handle mostly safe casts and refactor loop generation
-   [`ef3f025`](https://github.com/stdlib-js/stdlib/commit/ef3f025dad7f2b8a5a451b9cc3ec822cc66c1c2a) - address copy-paste mistake
-   [`186033e`](https://github.com/stdlib-js/stdlib/commit/186033e3cccf7faffaad1c101404de68f688027e) - address off-by-one bug
-   [`95313b8`](https://github.com/stdlib-js/stdlib/commit/95313b80fc669b87cf31298db9e03ff25cfdd312) - address off-by-one bug
-   [`c52126b`](https://github.com/stdlib-js/stdlib/commit/c52126b350f55f8d0b6a2622e367acdad9920dd6) - address off-by-one bug
-   [`12d0130`](https://github.com/stdlib-js/stdlib/commit/12d013004ea30a7d6eaf515df4875eee42feee89) - address off-by-one bug
-   [`b7368a4`](https://github.com/stdlib-js/stdlib/commit/b7368a45d5b0cc0bbdf695291837eee3d726da0a) - handle edge case when provided an empty ndarray
-   [`f84c1a6`](https://github.com/stdlib-js/stdlib/commit/f84c1a6ecbaf68b7dfbeef4576111bc277885d1a) - remove unused parameter
-   [`2848c77`](https://github.com/stdlib-js/stdlib/commit/2848c77bb0cf8fd2fc78fe72095a1aad2e545a36) - improve type specificity, remove unreachable path, and fix docs
-   [`5b491c9`](https://github.com/stdlib-js/stdlib/commit/5b491c98f454c2413c23eaa901543bef9e3642f2) - allow enums to be nonpositive integers
-   [`a278663`](https://github.com/stdlib-js/stdlib/commit/a2786634547c68e950444c8a16d522d2ab79e335) - ensure \"generic\" data type objects are considered valid
-   [`f8e5205`](https://github.com/stdlib-js/stdlib/commit/f8e520591bc2a8d8436ebb4fbe1604a7376105cd) - use correct `sliceAssign` alias
-   [`08c21f1`](https://github.com/stdlib-js/stdlib/commit/08c21f19a3dc1c7352e4760c19c1ec8aab714b54) - update return type
-   [`97d7e56`](https://github.com/stdlib-js/stdlib/commit/97d7e567e463ab9942c9d1188bc0c5786827e09b) - update return type
-   [`6f6da0a`](https://github.com/stdlib-js/stdlib/commit/6f6da0afaa12ef31691ae659f6a005f140d81cd1) - add missing argument to format strings
-   [`2b5e5c6`](https://github.com/stdlib-js/stdlib/commit/2b5e5c6be9fe4b9f1a0e235a6b50c4fe5554707b) - account for edge case where `n <= 0`
-   [`fd9991b`](https://github.com/stdlib-js/stdlib/commit/fd9991b94b618d3adfd81f177ddda412388bf1df) - remove conditional
-   [`6d74243`](https://github.com/stdlib-js/stdlib/commit/6d742438beb8e7fe0de4ecfbc82083da16a0a83c) - ensure correct type when providing a `dtype` option
-   [`57a9400`](https://github.com/stdlib-js/stdlib/commit/57a9400329d0570d2b25ad6b87d4d9a74d7fc28b) - avoid strict equality check
-   [`d5e1c28`](https://github.com/stdlib-js/stdlib/commit/d5e1c28e6821d21da0b79090ebd3cf903f036aae) - maintain floating-point precision
-   [`8983f46`](https://github.com/stdlib-js/stdlib/commit/8983f46c72781a991814dcf9a6e08db27cd12e39) - use correct variable
-   [`69e5523`](https://github.com/stdlib-js/stdlib/commit/69e5523ca6858e8488fe671f61b9a8c16e7044c7) - use correct variable
-   [`04c9415`](https://github.com/stdlib-js/stdlib/commit/04c941540b13db13db7f312a6f91dd120940cdc2) - use correct variable
-   [`d9d7221`](https://github.com/stdlib-js/stdlib/commit/d9d7221f237eefbf51e55782acc2d068f616d9ae) - remove double semicolon in TypeScript example
-   [`ccbe916`](https://github.com/stdlib-js/stdlib/commit/ccbe91618e58d7955db65dcf29cdcb2651408857) - remove stray include
-   [`73e569f`](https://github.com/stdlib-js/stdlib/commit/73e569fd71650dbd2c18ce3fec9c373767fcb027) - address assignment bug
-   [`b00978b`](https://github.com/stdlib-js/stdlib/commit/b00978b67f6f32f7f6a343f29685ff4da30bd89d) - address assignment bug
-   [`5efa5d7`](https://github.com/stdlib-js/stdlib/commit/5efa5d79b4e9348e431e35cbd2657982a78455cc) - address assignment bug
-   [`5bd6766`](https://github.com/stdlib-js/stdlib/commit/5bd6766b5f833dfeded978ddf8078909d6b526be) - address assignment bug
-   [`cae1beb`](https://github.com/stdlib-js/stdlib/commit/cae1bebbed3f299a18e786a150625582b54763a2) - address assignment bug
-   [`f2f4cba`](https://github.com/stdlib-js/stdlib/commit/f2f4cba93e4b45064b4197f7c90f22abf8f3fb8c) - address assignment bug
-   [`e4dd1ed`](https://github.com/stdlib-js/stdlib/commit/e4dd1ed8bf809ec7c8c34fd8c5dae03f5ed7cdf3) - use correct name in package.json
-   [`8df8042`](https://github.com/stdlib-js/stdlib/commit/8df804279a206bd3b8f2e2fd7016170836ca9381) - add newly supported data types
-   [`bd03989`](https://github.com/stdlib-js/stdlib/commit/bd03989d684053a787d91f33dc9f7e5963d8f478) - add missing table
-   [`c86cb96`](https://github.com/stdlib-js/stdlib/commit/c86cb96872dce4d7b508daf43886e10c0fedad8f) - update require path
-   [`0ddb52b`](https://github.com/stdlib-js/stdlib/commit/0ddb52b2f0719c4dce9aa2e5a7fd1d1112dae6e5) - update require path
-   [`3f6c0ff`](https://github.com/stdlib-js/stdlib/commit/3f6c0ffd9568665b54d0547b0550b2c96505bed6) - address increment bug
-   [`4d29349`](https://github.com/stdlib-js/stdlib/commit/4d29349017e6d62d7f72aa0c3a86a24fdd83e86a) - address increment bug
-   [`d1f5820`](https://github.com/stdlib-js/stdlib/commit/d1f58208fc95174fcfce03f00df278a8190578de) - address increment bug
-   [`495669a`](https://github.com/stdlib-js/stdlib/commit/495669aaf5064ff0043a6ceab9216a3b8c1c84f1) - update assertion
-   [`a300862`](https://github.com/stdlib-js/stdlib/commit/a300862d4f05d4d8bd85f1e235db93ad5d35a767) - address increment bugs
-   [`fab9873`](https://github.com/stdlib-js/stdlib/commit/fab9873a907807195f2f6673b5b97f09e383bd69) - address index bug
-   [`a4f78ea`](https://github.com/stdlib-js/stdlib/commit/a4f78ea79e24bab68ce4f3381c8bc9fb685bd002) - account for loop tiling when generating list of indices
-   [`99be29d`](https://github.com/stdlib-js/stdlib/commit/99be29d87a59460302f43792e0f24b4dbe128dab) - account for loop tiling when generating list of indices
-   [`9a1ee35`](https://github.com/stdlib-js/stdlib/commit/9a1ee35193c5c474720c58f34d9584f41108bc5c) - account for loop tiling when generating list of indices
-   [`ae2b9a3`](https://github.com/stdlib-js/stdlib/commit/ae2b9a327b74ca7bdc03996cbb77a87053d19896) - use resolved order when computing loop variables
-   [`9bc10d4`](https://github.com/stdlib-js/stdlib/commit/9bc10d4dc2b9afe6b55ca2b6e17c165e9dd2a88d) - use resolved order when computing loop variables
-   [`ccc7890`](https://github.com/stdlib-js/stdlib/commit/ccc7890aee959303e2defbc627b32f66b18535eb) - check for row-major value
-   [`d066ec9`](https://github.com/stdlib-js/stdlib/commit/d066ec94f0484e735ea8025e7c9339f248c8d450) - check for row-major value
-   [`4795826`](https://github.com/stdlib-js/stdlib/commit/47958261521f7d00ccd325cb978e55af39b9cbe0) - check for row-major value
-   [`a8bac64`](https://github.com/stdlib-js/stdlib/commit/a8bac644b23c4413a566f309b43857ad779f05cc) - check for row-major value
-   [`7583774`](https://github.com/stdlib-js/stdlib/commit/7583774f4307a69b9e364a2e60c14ee034fa02a9) - use resolved order when computing loop variables
-   [`b9e9eca`](https://github.com/stdlib-js/stdlib/commit/b9e9eca93c4611a77122090ab8e589e6ba82e47b) - use resolved order when computing loop variables
-   [`1e0917b`](https://github.com/stdlib-js/stdlib/commit/1e0917b1bba1d273d93e8fa97cc8a060661bbbf0) - use resolved order when computing loop variables
-   [`92bf1a1`](https://github.com/stdlib-js/stdlib/commit/92bf1a12b2398ec5823eb3094bdc89f88d9876a7) - use resolved order when computing loop variables
-   [`742b7ec`](https://github.com/stdlib-js/stdlib/commit/742b7ec1f60fc811148afcea78cfc36dc1018e24) - use resolved order when computing loop variables
-   [`a19b8f2`](https://github.com/stdlib-js/stdlib/commit/a19b8f2405c62dd79247ef4c3a9a1cadda1f3576) - use resolved order when computing loop variables
-   [`f7cf8ed`](https://github.com/stdlib-js/stdlib/commit/f7cf8ed8066b7b2fe18a9b9bc6ed1226eb1cc1ea) - use resolved order when computing loop variables
-   [`f10dd8c`](https://github.com/stdlib-js/stdlib/commit/f10dd8ccbd1c245467d156a1b87f5eb2ba47e0ad) - use resolved order when computing loop variables
-   [`6c09182`](https://github.com/stdlib-js/stdlib/commit/6c09182156a8a7d13e52660e278b52d9d6b0166a) - use resolved order when computing loop variables
-   [`ca6378c`](https://github.com/stdlib-js/stdlib/commit/ca6378c56d971ae1c08f162bfda933b7b2fc04cf) - use resolved order when computing loop variables
-   [`ab22671`](https://github.com/stdlib-js/stdlib/commit/ab2267149121cf347c5be11d7bfc7ee64e4f663a) - use resolved order when computing loop variables
-   [`18036a4`](https://github.com/stdlib-js/stdlib/commit/18036a4b73cbae2f90f5ce929645d1eb769138dc) - use resolved order when determining increment offsets
-   [`3ce09af`](https://github.com/stdlib-js/stdlib/commit/3ce09af9819ae7dbaad178179264fc84c5db5690) - ensure separate array instance for each memory layout
-   [`7c29c2d`](https://github.com/stdlib-js/stdlib/commit/7c29c2d3aea7b8d0396a77f6781d7d76bd7adde4) - use computed order
-   [`8722299`](https://github.com/stdlib-js/stdlib/commit/8722299df603836eaf1aba2404e833f77db4ed0b) - use computed order
-   [`e0a04fe`](https://github.com/stdlib-js/stdlib/commit/e0a04fe3cbdcab5adb4529158d2ccf085fb971a6) - use computed order
-   [`3fbb654`](https://github.com/stdlib-js/stdlib/commit/3fbb6542732cd06fc8d54b9bea5734261ab7c871) - use computed order
-   [`aa86262`](https://github.com/stdlib-js/stdlib/commit/aa862629c2826d5f0b9e69c64264eea89ea1de7d) - use computed order
-   [`71e6a7f`](https://github.com/stdlib-js/stdlib/commit/71e6a7f82bcc08d20d09772ba0e99c825be191bf) - use computed order
-   [`23f47b4`](https://github.com/stdlib-js/stdlib/commit/23f47b4ef44cb8bbdc7009c403630d003af9c0a2) - use computed order
-   [`1473377`](https://github.com/stdlib-js/stdlib/commit/1473377ac4faecd7ff1448fb7972d851c3e8b2a8) - use computed order
-   [`f44eb41`](https://github.com/stdlib-js/stdlib/commit/f44eb41a8314b3f305d88617d26b78a4c7d7e888) - provide z dtype
-   [`ccba75e`](https://github.com/stdlib-js/stdlib/commit/ccba75ea9ec47fe7ccc85f87dff6c9759294094e) - address off-by-one error
-   [`954292d`](https://github.com/stdlib-js/stdlib/commit/954292d127bf5dfd360df92ab5e73bac33a9b673) - address off-by-one error
-   [`f3e3561`](https://github.com/stdlib-js/stdlib/commit/f3e3561a46cca1fbb13c0a1b5eb5f5475ef9b032) - address off-by-one error
-   [`79f6ac4`](https://github.com/stdlib-js/stdlib/commit/79f6ac4a6aa789b2e012126b8b485c8173a89f11) - accumulate in the default real-valued floating-point dtype
-   [`ebe55b2`](https://github.com/stdlib-js/stdlib/commit/ebe55b2015d81d3b0f7288dc87451a2f0d362d47) - update hash table
-   [`b43db40`](https://github.com/stdlib-js/stdlib/commit/b43db40273306f34ee9cde05d82c7fb9207aeb2b) - ensure correct ndarray argument order where output ndarray should be second ndarray argument
-   [`ac10964`](https://github.com/stdlib-js/stdlib/commit/ac109649d1cfad63800282f0d509aff419bfeb33) - ensure correct table validation
-   [`0216d98`](https://github.com/stdlib-js/stdlib/commit/0216d98429db599b577ac3b5dd89bc6b72902e1c) - verify that input and output ndarrays have same number of dimensions
-   [`ad90a38`](https://github.com/stdlib-js/stdlib/commit/ad90a38e1d8eabd6476c7c086ac1f82f2742d386) - ensure correct shape and strides
-   [`1d0c130`](https://github.com/stdlib-js/stdlib/commit/1d0c13090eff8e9802ebd43c8628529309895b11) - ensure correct shape and strides
-   [`f7bb91c`](https://github.com/stdlib-js/stdlib/commit/f7bb91c2aa3b31c86ddd57cfd3396632c78d42c0) - ensure support for zero-dimensional shapes
-   [`046926b`](https://github.com/stdlib-js/stdlib/commit/046926b9a0ad4643802944ef110b1cfe1eb488c9) - ensure support for zero-dimensional shapes
-   [`86632f3`](https://github.com/stdlib-js/stdlib/commit/86632f3d1a2de336941303b32e994c870bcaeb71) - check for duplicate indices
-   [`07710f8`](https://github.com/stdlib-js/stdlib/commit/07710f849133f4414b37a19a96fb3ccdad7538d5) - check for duplicate indices
-   [`cdc66ce`](https://github.com/stdlib-js/stdlib/commit/cdc66ce1876b95dd8c23aa2f869aebe9b842e86e) - remove unused parameters
-   [`0ede0da`](https://github.com/stdlib-js/stdlib/commit/0ede0dafa46ddea7dfce7be63250ca9ae0c1c546) - add missing imports in `ndarray/base/unary-reduce-subarray` [(#6642)](https://github.com/stdlib-js/stdlib/pull/6642)
-   [`605c582`](https://github.com/stdlib-js/stdlib/commit/605c5828fe6efeae442d8df17d29404d2acb759f) - update error message
-   [`0836dce`](https://github.com/stdlib-js/stdlib/commit/0836dce5df85cb2cc185c65ca839aa99f30eb9e1) - update error message
-   [`f0d205d`](https://github.com/stdlib-js/stdlib/commit/f0d205d7073055c7a69f1ba7ccee95671ab762ba) - address indexing error
-   [`043dc69`](https://github.com/stdlib-js/stdlib/commit/043dc69c76ea6780cbba2c223417fccda4685c7a) - handle 0d edge case
-   [`6f61b2d`](https://github.com/stdlib-js/stdlib/commit/6f61b2dfab95f59ff05a07769b777f5012e1c193) - handle edge case when `dims=[]`
-   [`5768926`](https://github.com/stdlib-js/stdlib/commit/5768926be4fb253947f5d44bcf6b9d8bb5c75274) - update error message
-   [`7378f4d`](https://github.com/stdlib-js/stdlib/commit/7378f4db96fc059523a6f181388aa8f4fa202675) - ensure support when providing no dimensions to reduce
-   [`91778b7`](https://github.com/stdlib-js/stdlib/commit/91778b7ca6ae2c6ee0c6017687426c3952d90098) - handle scenario where a core dimension is zero
-   [`54de8ff`](https://github.com/stdlib-js/stdlib/commit/54de8ff8a11f970858032265f2bc5caeba082479) - update default type
-   [`1aca9d3`](https://github.com/stdlib-js/stdlib/commit/1aca9d37e47e33c03b94bb5b128647c7387172e2) - update type defn
-   [`1e48327`](https://github.com/stdlib-js/stdlib/commit/1e48327f169d8cd8adf1177f92d5147077edbfe7) - handle zero-dimensional ndarrays
-   [`5f03a9c`](https://github.com/stdlib-js/stdlib/commit/5f03a9c9c4192b27996e9fb22959ca948230396a) - update function names and fix buffer dtype
-   [`f22a9ab`](https://github.com/stdlib-js/stdlib/commit/f22a9ab1c1c50aacc3529b77401469c915f79aaf) - ensure support for allocating zero-dimensional ndarrays
-   [`835bd41`](https://github.com/stdlib-js/stdlib/commit/835bd415145e4f72c46ec7222a2f90fbcc79b791) - remove extra slash
-   [`c274741`](https://github.com/stdlib-js/stdlib/commit/c274741b9abb10df5dc8a887ca2500db5bb506c0) - define constant pointer
-   [`e76a62f`](https://github.com/stdlib-js/stdlib/commit/e76a62fbd4563eaa921bbfe5e4b515ec8a2668bf) - set pointer to constant
-   [`ba9b416`](https://github.com/stdlib-js/stdlib/commit/ba9b4160f16f1ae1a7f8603920ae0a9f43e6b29f) - rename `bool` to `boolean` to match data type kind and avoid conflict with `bool` data type
-   [`2e9ea06`](https://github.com/stdlib-js/stdlib/commit/2e9ea0690e40506e0c09764f40f8163fb0c7ff7c) - update signatures
-   [`c82563a`](https://github.com/stdlib-js/stdlib/commit/c82563aa50c03568da53abce9420b97924f60e3f) - remove continuation
-   [`52f7ac2`](https://github.com/stdlib-js/stdlib/commit/52f7ac26eff82f57ccfca5a3b04c15dbacad074e) - use correct stride
-   [`e689326`](https://github.com/stdlib-js/stdlib/commit/e68932672651e213b4cf6500100d7055b794ba82) - use correct stride
-   [`712a9a8`](https://github.com/stdlib-js/stdlib/commit/712a9a8554f59fdfe520c4e2daafdbfd93637c76) - compute singleton strides as if strides computed apriori
-   [`5e2bbef`](https://github.com/stdlib-js/stdlib/commit/5e2bbef14efd5937e23047c01af0e740e6cbd4f6) - add missing boolean array support
-   [`be3e0b9`](https://github.com/stdlib-js/stdlib/commit/be3e0b984eb981caa758172dc7179cbd6a118a2e) - treat generic accessor arrays similar to built-in generic arrays
-   [`aea44c9`](https://github.com/stdlib-js/stdlib/commit/aea44c9c8699a4d748c0db70d4a60801bfc03c40) - update loop limit
-   [`b4502fb`](https://github.com/stdlib-js/stdlib/commit/b4502fbc4da03910f86c66e68b53e93e99e3e933) - remove perf logic in order to ensure expected indices in callback
-   [`a299630`](https://github.com/stdlib-js/stdlib/commit/a299630d08a49ba51c6e3501fbd7d215338ca23a) - avoid potential external mutation

</section>

<!-- /.bug-fixes -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`142964b`](https://github.com/stdlib-js/stdlib/commit/142964bca2c6774129f0807bcb9786ebc373646d): add additional type parameters

    -   To migrate, users should update their signatures according to the
        types of the additional array arguments provided to the strided
        function. For fixed arity strided function wrappers, the previous
        declarations would choke, as they expected such wrappers to be
        variadic in the number of accepted arrays. This commit rectifies
        that by enumerating various fixed array arity signatures.

-   [`98b02ad`](https://github.com/stdlib-js/stdlib/commit/98b02adb85c1a0644510dddd2fab2c1b6b61c2eb): update `ndarray/base` TypeScript declarations
-   [`b77641d`](https://github.com/stdlib-js/stdlib/commit/b77641d288f89a5333abf07b421cf54e575c5d03): add writable parameter to and always return a new ndarray in `removeSingletonDimensions`

    -   To migrate, in order to preserve prior writable behavior, users should set the final parameter equal to a boolean indicating whether the input ndarray is writable. If not, pass `false`; if yes, pass `true`.
        To preserve prior behavior in which the input ndarray is returned if it does not have singleton dimensions, use `maybeRemoveSingletonDimensions`.

-   [`9df924b`](https://github.com/stdlib-js/stdlib/commit/9df924b5f0b773c8b06d06b40e54dee75059ce08): add writable parameter

    -   To migrate and preserve prior behavior, users should always pass `true` for the second parameter.

-   [`e947540`](https://github.com/stdlib-js/stdlib/commit/e947540a4e87841d7bf140094e20b2768250de11): add writable parameter and always return a new view

    -   To migrate, in order to preserve prior writable behavior, users should set the final parameter equal to a boolean indicating whether the input ndarray is writable. If not, pass `false`; if yes, pass `true`.
        To preserve prior behavior in which the input ndarray is returned if it does not have singleton dimensions, use `ndarray/base/maybe-remove-singleton-dimensions`.

-   [`cf38d87`](https://github.com/stdlib-js/stdlib/commit/cf38d87a6820408d2ec054cbf0e20561e8352deb): rename `stdlib_ndarray_bytelength` to `stdlib_ndarray_byte_length`

    -   To migrate, users using the C API should update their call signatures
        accordingly.

-   [`45ca891`](https://github.com/stdlib-js/stdlib/commit/45ca891a86f94011ad8b407ba8cf53a7cecbb7b5): rename `with` to `ndarrayWith` in `ndarray` namespace

    -   Users should migrate to the new function name when using it directly via the namespace object.

-   [`3c567b6`](https://github.com/stdlib-js/stdlib/commit/3c567b634cf5e5fa5e31b64f94206db5b4a88133): add `writable` parameter

    -   To migrate, users should explicitly provide a third argument indicating whether the ndarray returned by `expandDimensions` should be read-only. To preserve previous behavior, users should set the third argument to a boolean indicating whether a provided input ndarray is read-only.

-   [`f475c84`](https://github.com/stdlib-js/stdlib/commit/f475c843a4b1579eef6533e464e4c16766d7ecdd): add `writable` parameter

    -   To migrate, users should explicitly provide a third argument indicating whether to return a read-only ndarray. To preserve prior behavior, users should provide a boolean based on whether an input ndarray is read-only.

-   [`327cda9`](https://github.com/stdlib-js/stdlib/commit/327cda9b2dda086b20da9ce256df388573486946): move `dim` argument to option

    -   To migrate, users wanting to specify a dimension along which to concatenate input arrays should provide an object containing a `dim` property.

-   [`a7cbc8d`](https://github.com/stdlib-js/stdlib/commit/a7cbc8dbdbd69453891b1d5ffc1fcca9126910e2): move `dim` argument to options object

    -   To migrate, users should replace any usage of an optional `dim` argument with an options object with a `dim` property (e.g., `{'dim': -1}`).

-   [`626f31e`](https://github.com/stdlib-js/stdlib/commit/626f31e5f7aa40d0dc64f48fa3b9c4f87f9bf30c): add `writable` parameter

    -   To migrate, users should be explicit in terms of whether a writable or read-only ndarray is returned. The previous behavior only returned a read-only array when provided a read-only array. The responsibility for determining the appropriate return value behavior is now pushed to userland.

-   [`fdd3aa1`](https://github.com/stdlib-js/stdlib/commit/fdd3aa1bd398edec9c30a05569b05a3aba1897ec): update `ndarray` TypeScript declarations
-   [`b760fb5`](https://github.com/stdlib-js/stdlib/commit/b760fb5724fb36fb9ae5b18aaf642b3f25037cec): rename `sentinelValue` option to `sentinel`

    -   To migrate, users should update their usage of `sentinelValue` to use just `sentinel`.

-   [`97834dd`](https://github.com/stdlib-js/stdlib/commit/97834ddd6f863bd8e9b30ce10966f5db8a1f48b2): remove package

    -   To migrate, users should use `ndarray/base/unary-reduce-strided1d-assign-struct`
        which provides the exact same API and behavior.

-   [`4115e86`](https://github.com/stdlib-js/stdlib/commit/4115e8662062db0f878fe9cf33293fbf308d352f): rename alias from `unaryReduceStrided1dToStruct` to `unaryReduceStrided1dAssignStruct`
-   [`7507be0`](https://github.com/stdlib-js/stdlib/commit/7507be008cc27aa0c74770a29cd4b4507eca6745): replace policy string argument with a policy object
-   [`f0602e3`](https://github.com/stdlib-js/stdlib/commit/f0602e31fcfab3c05954ac9b3d37ae01d3f51b6b): replace policy string argument with a policy object
-   [`9f35a29`](https://github.com/stdlib-js/stdlib/commit/9f35a299838dee39db10a82b498884bc045383bb): replace policy string argument with a policy object
-   [`a044e35`](https://github.com/stdlib-js/stdlib/commit/a044e354764d59dd965c90a4317f1b3898a83d6d): replace policy string argument with a policy object
-   [`270d773`](https://github.com/stdlib-js/stdlib/commit/270d77340c33be953ec29ca4d1924fffdb18df0b): modify dispatch table to support type signatures
-   [`2b48dd6`](https://github.com/stdlib-js/stdlib/commit/2b48dd67916dc94703baac7f524b3136e8014f1c): modify dispatch table to support type signatures
-   [`d4f8189`](https://github.com/stdlib-js/stdlib/commit/d4f8189e03d81f54c5483ffb016ca967a3888565): modify dispatch table to support type signatures
-   [`d287f8e`](https://github.com/stdlib-js/stdlib/commit/d287f8e4a80211270e9fa96e05a17d6d1a9d2655): modify dispatch table to support type signatures
-   [`2f0aa48`](https://github.com/stdlib-js/stdlib/commit/2f0aa48ef6d561779d4bd4c4a54fe00a5a26c0e1): remove `mulf` symbol

    -   To migrate, users should access the same symbol via the `number/float32/base` namespace.

-   [`8b1548f`](https://github.com/stdlib-js/stdlib/commit/8b1548fb45c1ff131f5edac20cb984344a2d28ec): update namespace declarations

    -   To migrate, users should consult the corresponding packages containing the respective implementations to determine what is breaking. The primary breakages come from the `blas/*` namespace, where we recently refactored how top-level BLAS APIs operate on input arguments.

</section>

<!-- /.breaking-changes -->

<section class="issues">

### Closed Issues

A total of 50 issues were closed in this release:

[#5526](https://github.com/stdlib-js/stdlib/issues/5526), [#5788](https://github.com/stdlib-js/stdlib/issues/5788), [#5960](https://github.com/stdlib-js/stdlib/issues/5960), [#6053](https://github.com/stdlib-js/stdlib/issues/6053), [#6236](https://github.com/stdlib-js/stdlib/issues/6236), [#6456](https://github.com/stdlib-js/stdlib/issues/6456), [#6457](https://github.com/stdlib-js/stdlib/issues/6457), [#6473](https://github.com/stdlib-js/stdlib/issues/6473), [#6521](https://github.com/stdlib-js/stdlib/issues/6521), [#6574](https://github.com/stdlib-js/stdlib/issues/6574), [#6589](https://github.com/stdlib-js/stdlib/issues/6589), [#6604](https://github.com/stdlib-js/stdlib/issues/6604), [#6663](https://github.com/stdlib-js/stdlib/issues/6663), [#6776](https://github.com/stdlib-js/stdlib/issues/6776), [#6933](https://github.com/stdlib-js/stdlib/issues/6933), [#7114](https://github.com/stdlib-js/stdlib/issues/7114), [#7135](https://github.com/stdlib-js/stdlib/issues/7135), [#7215](https://github.com/stdlib-js/stdlib/issues/7215), [#7296](https://github.com/stdlib-js/stdlib/issues/7296), [#7395](https://github.com/stdlib-js/stdlib/issues/7395), [#7554](https://github.com/stdlib-js/stdlib/issues/7554), [#7626](https://github.com/stdlib-js/stdlib/issues/7626), [#7767](https://github.com/stdlib-js/stdlib/issues/7767), [#7973](https://github.com/stdlib-js/stdlib/issues/7973), [#8129](https://github.com/stdlib-js/stdlib/issues/8129), [#8156](https://github.com/stdlib-js/stdlib/issues/8156), [#8159](https://github.com/stdlib-js/stdlib/issues/8159), [#8189](https://github.com/stdlib-js/stdlib/issues/8189), [#8196](https://github.com/stdlib-js/stdlib/issues/8196), [#8225](https://github.com/stdlib-js/stdlib/issues/8225), [#8308](https://github.com/stdlib-js/stdlib/issues/8308), [#8484](https://github.com/stdlib-js/stdlib/issues/8484), [#8508](https://github.com/stdlib-js/stdlib/issues/8508), [#8515](https://github.com/stdlib-js/stdlib/issues/8515), [#8563](https://github.com/stdlib-js/stdlib/issues/8563), [#8608](https://github.com/stdlib-js/stdlib/issues/8608), [#8796](https://github.com/stdlib-js/stdlib/issues/8796), [#9109](https://github.com/stdlib-js/stdlib/issues/9109), [#9462](https://github.com/stdlib-js/stdlib/issues/9462), [#9569](https://github.com/stdlib-js/stdlib/issues/9569), [#9570](https://github.com/stdlib-js/stdlib/issues/9570), [#9792](https://github.com/stdlib-js/stdlib/issues/9792), [#9843](https://github.com/stdlib-js/stdlib/issues/9843), [#10378](https://github.com/stdlib-js/stdlib/issues/10378), [#10708](https://github.com/stdlib-js/stdlib/issues/10708), [#11152](https://github.com/stdlib-js/stdlib/issues/11152), [#11326](https://github.com/stdlib-js/stdlib/issues/11326), [#11334](https://github.com/stdlib-js/stdlib/issues/11334), [#11347](https://github.com/stdlib-js/stdlib/issues/11347), [#12209](https://github.com/stdlib-js/stdlib/issues/12209)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`7587c51`](https://github.com/stdlib-js/stdlib/commit/7587c516c9cf38a7048079bf01c42135061b8d98) - **docs:** propagate TSDoc declaration fixes to sibling packages [(#12524)](https://github.com/stdlib-js/stdlib/pull/12524) _(by Philipp Burckhardt)_
-   [`f7a08b6`](https://github.com/stdlib-js/stdlib/commit/f7a08b6ce746cb67f028eabec46455e0642e3758) - **docs:** align `package.json` descriptions with imperative-mood convention [(#12431)](https://github.com/stdlib-js/stdlib/pull/12431) _(by Philipp Burckhardt)_
-   [`510d710`](https://github.com/stdlib-js/stdlib/commit/510d7100ba882850675520a6fe8be6219fb05076) - **docs:** propagate recent develop fixes to sibling packages [(#12400)](https://github.com/stdlib-js/stdlib/pull/12400) _(by Philipp Burckhardt)_
-   [`9d35248`](https://github.com/stdlib-js/stdlib/commit/9d3524866ec6833c164e5f56bc6197d63faafb48) - **docs:** update related packages sections [(#12386)](https://github.com/stdlib-js/stdlib/pull/12386) _(by stdlib-bot)_
-   [`ece1cb0`](https://github.com/stdlib-js/stdlib/commit/ece1cb034f55713dfc2c677e7a8fb091e090f099) - **docs:** update related packages sections [(#12326)](https://github.com/stdlib-js/stdlib/pull/12326) _(by stdlib-bot)_
-   [`8ff59d6`](https://github.com/stdlib-js/stdlib/commit/8ff59d63eaa88d252f5404e3b3affdf5c66821d5) - **chore:** propagate `blas/*` JSDoc and `cscal` header fixes to siblings [(#12318)](https://github.com/stdlib-js/stdlib/pull/12318) _(by Philipp Burckhardt)_
-   [`f42a835`](https://github.com/stdlib-js/stdlib/commit/f42a835a111bc9a78805bbe096bb6c90a182ea6c) - **docs:** update related packages sections [(#12293)](https://github.com/stdlib-js/stdlib/pull/12293) _(by stdlib-bot)_
-   [`03150a9`](https://github.com/stdlib-js/stdlib/commit/03150a9b33931a90b5e1b374f8a7c511baeaa2cb) - **feat:** update `ndarray/base` TypeScript declarations [(#12259)](https://github.com/stdlib-js/stdlib/pull/12259) _(by stdlib-bot)_
-   [`a2fcfdb`](https://github.com/stdlib-js/stdlib/commit/a2fcfdb247058815043c86fa2d2f93a4b6a7a0c7) - **docs:** improve doctests for ndarray instances in `ndarray/fill` [(#12248)](https://github.com/stdlib-js/stdlib/pull/12248) _(by Nightt)_
-   [`008cf16`](https://github.com/stdlib-js/stdlib/commit/008cf164e7790c1e318752b409b86100d91e1f69) - **docs:** update related packages sections [(#12223)](https://github.com/stdlib-js/stdlib/pull/12223) _(by stdlib-bot)_
-   [`1a5e918`](https://github.com/stdlib-js/stdlib/commit/1a5e918630d60846c8a45a1f51687ed441c54dbe) - **bench:** refactor to use string interpolation in `ndarray/base` [(#11437)](https://github.com/stdlib-js/stdlib/pull/11437) _(by Karan Anand)_
-   [`b2f66e9`](https://github.com/stdlib-js/stdlib/commit/b2f66e9b5dde7a2a858d27dfd27bd9ec490c9b56) - **fix:** ensure correct order is returned and fix heading [(#12217)](https://github.com/stdlib-js/stdlib/pull/12217) _(by Philipp Burckhardt)_
-   [`ad8f9b5`](https://github.com/stdlib-js/stdlib/commit/ad8f9b59d9838fadeac1c3a7d53a5c6cfcf11365) - **bench:** refactor to use string interpolation in `ndarray/base` [(#11431)](https://github.com/stdlib-js/stdlib/pull/11431) _(by Karan Anand)_
-   [`8bc28dd`](https://github.com/stdlib-js/stdlib/commit/8bc28dd32b2b136b57c4c5c5d9298988e8d1ef47) - **refactor:** use utility to create objects having a consistent hidden shape _(by Athan Reines)_
-   [`050caba`](https://github.com/stdlib-js/stdlib/commit/050cabae51fef57497301d6a63e0e52fb929167d) - **docs:** update namespace table of contents [(#12213)](https://github.com/stdlib-js/stdlib/pull/12213) _(by stdlib-bot)_
-   [`ffbae89`](https://github.com/stdlib-js/stdlib/commit/ffbae8968bd9c767c100864a4c638037e517b734) - **chore:** fix C lint errors [(#12210)](https://github.com/stdlib-js/stdlib/pull/12210) _(by Geo Daoyu)_
-   [`62d6dcc`](https://github.com/stdlib-js/stdlib/commit/62d6dcc0bd4c36e07c629811ab23831bfe65bf7a) - **fix:** avoid duplicate validation overhead and fix default order resolution _(by Athan Reines)_
-   [`0a917be`](https://github.com/stdlib-js/stdlib/commit/0a917be06f551443b9182813d5110711eefffae9) - **fix:** fallback to default order when computing strides _(by Athan Reines)_
-   [`1044235`](https://github.com/stdlib-js/stdlib/commit/1044235dd87754267232ac808add6c4bc30b064e) - **fix:** fallback to default order upon ambiguous input _(by Athan Reines)_
-   [`1fb7122`](https://github.com/stdlib-js/stdlib/commit/1fb712227d209a2190b44a268e9e9e1465020fdb) - **refactor:** use dedicated descriptor utility _(by Athan Reines)_
-   [`71da5f4`](https://github.com/stdlib-js/stdlib/commit/71da5f45e9be4fc41109a09df18b0ae4aadd0a4b) - **feat:** add `ndarraylike2descriptor` to namespace _(by Athan Reines)_
-   [`cba1074`](https://github.com/stdlib-js/stdlib/commit/cba107442ad2820bdb3d7abe470e5a6bf4398442) - **feat:** add `ndarray/base/ndarraylike2descriptor` _(by Athan Reines)_
-   [`2384460`](https://github.com/stdlib-js/stdlib/commit/23844609387e67c18bc0db81a5abcacdce492ffc) - **docs:** propagate recent doc-note and grammar fixes to sibling packages [(#12193)](https://github.com/stdlib-js/stdlib/pull/12193) _(by Philipp Burckhardt)_
-   [`87326e1`](https://github.com/stdlib-js/stdlib/commit/87326e13e95d728df07199ffa9623bd2a676ae37) - **docs:** update namespace table of contents [(#12199)](https://github.com/stdlib-js/stdlib/pull/12199) _(by stdlib-bot)_
-   [`299fbc8`](https://github.com/stdlib-js/stdlib/commit/299fbc897aedf8a25da1ff9ac3ea15e93782dc20) - **docs:** update related packages sections [(#12196)](https://github.com/stdlib-js/stdlib/pull/12196) _(by stdlib-bot)_
-   [`9330de7`](https://github.com/stdlib-js/stdlib/commit/9330de700a97e4c3cdd6c0e4558f26e1e757178f) - **bench:** refactor to use string interpolation in `ndarray/base` [(#11430)](https://github.com/stdlib-js/stdlib/pull/11430) _(by Karan Anand, Athan Reines)_
-   [`7fab453`](https://github.com/stdlib-js/stdlib/commit/7fab4532629dccd39b59721b833da8a9128a3dec) - **bench:** refactor to use string interpolation in `ndarray/base` [(#11436)](https://github.com/stdlib-js/stdlib/pull/11436) _(by Karan Anand, Athan Reines)_
-   [`adb3e6a`](https://github.com/stdlib-js/stdlib/commit/adb3e6a9b5487a06a6f3c18e8d37650443248804) - **test:** use accessor functions _(by Athan Reines)_
-   [`d400b65`](https://github.com/stdlib-js/stdlib/commit/d400b65944bf4a27168d1f71ca4726d696d7fc9f) - **bench:** fix missing arguments _(by Athan Reines)_
-   [`8e2d42f`](https://github.com/stdlib-js/stdlib/commit/8e2d42fca06a86fef300cd3b1ef6ae8a6830514c) - **bench:** fix missing arguments _(by Athan Reines)_
-   [`1e7acc6`](https://github.com/stdlib-js/stdlib/commit/1e7acc6e50e0cf193de415fcb4d864755757aa99) - **test:** use accessor functions _(by Athan Reines)_
-   [`9451399`](https://github.com/stdlib-js/stdlib/commit/9451399044acb8234933b4a35723347e45def52a) - **bench:** refactor to use string interpolation in `ndarray/base` [(#11432)](https://github.com/stdlib-js/stdlib/pull/11432) _(by Karan Anand)_
-   [`a7b7b9c`](https://github.com/stdlib-js/stdlib/commit/a7b7b9cbd71fbef65e5c52c3d87c2552f4b704b9) - **docs:** update ToC _(by Athan Reines)_
-   [`558288c`](https://github.com/stdlib-js/stdlib/commit/558288c022c1a3612cb5924f1383d0c9d831ebbc) - **feat:** add `truesLike` to namespace _(by Athan Reines)_
-   [`17ab77f`](https://github.com/stdlib-js/stdlib/commit/17ab77f62dbb21592e3a8a856fada9ec08dce0d8) - **feat:** add `ndarray/trues-like` _(by Athan Reines)_
-   [`aa9b696`](https://github.com/stdlib-js/stdlib/commit/aa9b6964c02bcb3fd93e2f05506d83fc1470c08d) - **docs:** fix descriptions _(by Athan Reines)_
-   [`435de12`](https://github.com/stdlib-js/stdlib/commit/435de1206159d14c5501d39c85395b08e36a540e) - **test:** fix grammar in description _(by Athan Reines)_
-   [`598f6bd`](https://github.com/stdlib-js/stdlib/commit/598f6bda7563b2cb2a656dbd27ae1437c13a6091) - **feat:** add `falsesLike` to namespace _(by Athan Reines)_
-   [`51957bb`](https://github.com/stdlib-js/stdlib/commit/51957bb310d8dfb72455771eb669683f499ba9a0) - **feat:** add `ndarray/falses-like` _(by Athan Reines)_
-   [`612bd5d`](https://github.com/stdlib-js/stdlib/commit/612bd5d66a0c0c394b501f9aa660355079816960) - **test:** use ndarray instance rather than ndarray-like objects _(by Athan Reines)_
-   [`08ad397`](https://github.com/stdlib-js/stdlib/commit/08ad39702cee5aa0f6be202da23876076b66d5b3) - **test:** use ndarray instance rather than ndarray-like objects _(by Athan Reines)_
-   [`84ca269`](https://github.com/stdlib-js/stdlib/commit/84ca26945e2e2c705a1a0bfcb00bf0fd235f990b) - **test:** use ndarray instance rather than ndarray-like objects _(by Athan Reines)_
-   [`8a676c9`](https://github.com/stdlib-js/stdlib/commit/8a676c90f885ee4c0ffd9b324f4e4707ea025843) - **docs:** update namespace table of contents [(#12189)](https://github.com/stdlib-js/stdlib/pull/12189) _(by stdlib-bot)_
-   [`1816701`](https://github.com/stdlib-js/stdlib/commit/1816701617f0b3442bc898097ac129382cc699a3) - **docs:** update descriptions in `ndarray/base/*-like` packages [(#12145)](https://github.com/stdlib-js/stdlib/pull/12145) _(by Philipp Burckhardt)_
-   [`9e72d5a`](https://github.com/stdlib-js/stdlib/commit/9e72d5af562d400e9bd580faa9f80ed2ebc6aa4c) - **docs:** update related packages sections [(#12185)](https://github.com/stdlib-js/stdlib/pull/12185) _(by stdlib-bot)_
-   [`ef0c0ee`](https://github.com/stdlib-js/stdlib/commit/ef0c0ee0ca07b8e80443503eec824cb98a0f32fc) - **feat:** add `trues` to namespace _(by Athan Reines)_
-   [`afa41ed`](https://github.com/stdlib-js/stdlib/commit/afa41ed81e1f3a3d96baa463ad0df681b96490c3) - **feat:** add `ndarray/trues` _(by Athan Reines)_
-   [`356fa98`](https://github.com/stdlib-js/stdlib/commit/356fa98b0572792aa89fe8a36acdf1f4f629826f) - **docs:** add note _(by Athan Reines)_
-   [`3a2c420`](https://github.com/stdlib-js/stdlib/commit/3a2c4202494b17834a1d35227a9d79aa7339cac1) - **feat:** add `falses` to namespace _(by Athan Reines)_
-   [`fad2314`](https://github.com/stdlib-js/stdlib/commit/fad2314e74226b9cfc8c983a83cfd32a68360a56) - **feat:** add `ndarray/falses` _(by Athan Reines)_
-   [`b2eb5da`](https://github.com/stdlib-js/stdlib/commit/b2eb5da5b94858e0d40f62ebe33ef5f52d398acc) - **docs:** update related packages sections [(#12164)](https://github.com/stdlib-js/stdlib/pull/12164) _(by stdlib-bot)_
-   [`66ec9de`](https://github.com/stdlib-js/stdlib/commit/66ec9de8d5be3960d329762c2c132adcbd35337d) - **docs:** update namespace table of contents [(#12151)](https://github.com/stdlib-js/stdlib/pull/12151) _(by stdlib-bot)_
-   [`f0ed784`](https://github.com/stdlib-js/stdlib/commit/f0ed784caa00e817f71e1191b5db3853b57fa570) - **bench:** refactor to use string interpolation _(by Athan Reines)_
-   [`b7d612f`](https://github.com/stdlib-js/stdlib/commit/b7d612f111470f25c4798c31b3303dae56a76f53) - **test:** ensure support for dtype objects _(by Athan Reines)_
-   [`326e1cb`](https://github.com/stdlib-js/stdlib/commit/326e1cb6e7b06d68b93268376db4f76bd2aeacc4) - **test:** ensure support for dtype objects _(by Athan Reines)_
-   [`043d7df`](https://github.com/stdlib-js/stdlib/commit/043d7df01c4423ca2ef6b80f1003df5049f98296) - **feat:** add `truesLike` to namespace _(by Athan Reines)_
-   [`2e5a8c9`](https://github.com/stdlib-js/stdlib/commit/2e5a8c97037ab5c11bcddca57bb986994f9d5561) - **feat:** add `ndarray/base/trues-like` _(by Athan Reines)_
-   [`ff61c1a`](https://github.com/stdlib-js/stdlib/commit/ff61c1a0ff66321e8755b17eb152c86dc79ba18d) - **feat:** add `falsesLike` to namespace _(by Athan Reines)_
-   [`2dcfa84`](https://github.com/stdlib-js/stdlib/commit/2dcfa84001f8b3a2193c369a92000aea562ff861) - **feat:** add `ndarray/base/falses-like` _(by Athan Reines)_
-   [`4182122`](https://github.com/stdlib-js/stdlib/commit/4182122a377c6211171301c36c0a016680ba791c) - **fix:** ensure support for \"generic\" dtypes _(by Athan Reines)_
-   [`01768f7`](https://github.com/stdlib-js/stdlib/commit/01768f70991aa2e1f832ef36f38441666648c7e1) - **bench:** add \"generic\" dtype benchmark _(by Athan Reines)_
-   [`260d472`](https://github.com/stdlib-js/stdlib/commit/260d47287939928b367d40fea78f8c71af25231b) - **fix:** ensure support for \"generic\" dtypes _(by Athan Reines)_
-   [`138ca61`](https://github.com/stdlib-js/stdlib/commit/138ca61525f3b313a3bb20ae7967672360ec4623) - **feat:** add `nullsLike` to namespace _(by Athan Reines)_
-   [`be92fbb`](https://github.com/stdlib-js/stdlib/commit/be92fbbaf3cb95168421db5caa204e2427194671) - **feat:** add `ndarray/base/nulls-like` _(by Athan Reines)_
-   [`5f6ce93`](https://github.com/stdlib-js/stdlib/commit/5f6ce933d6e8794302bf652392b22d8811eef537) - **docs:** update namespace table of contents [(#12141)](https://github.com/stdlib-js/stdlib/pull/12141) _(by stdlib-bot)_
-   [`3220a54`](https://github.com/stdlib-js/stdlib/commit/3220a542b8dff991c11047065b68123ece76ab1b) - **chore:** propagate `ndarray/*` and `normal/*` fixes [(#12117)](https://github.com/stdlib-js/stdlib/pull/12117) _(by Philipp Burckhardt)_
-   [`ed4312c`](https://github.com/stdlib-js/stdlib/commit/ed4312c3a3ef001cdfb062efcfbddeade9396973) - **docs:** update namespace table of contents [(#12124)](https://github.com/stdlib-js/stdlib/pull/12124) _(by stdlib-bot)_
-   [`65cbb12`](https://github.com/stdlib-js/stdlib/commit/65cbb12790028bfb02c8128daeef950e7ac3d1be) - **docs:** remove invalid numpy keyword from `ndarray/nans` [(#12125)](https://github.com/stdlib-js/stdlib/pull/12125) _(by Philipp Burckhardt)_
-   [`a75c0b8`](https://github.com/stdlib-js/stdlib/commit/a75c0b8cb3f05a5b11f9c07eb2227c8ed86e796f) - **docs:** update ToC _(by Athan Reines)_
-   [`4c997ac`](https://github.com/stdlib-js/stdlib/commit/4c997accfed0300c421104372e2621ec943c6ecf) - **feat:** add `nans` to namespace _(by Athan Reines)_
-   [`360877d`](https://github.com/stdlib-js/stdlib/commit/360877d131df2be59d1c0e4bf77928309519a341) - **feat:** add `ndarray/nans` _(by Athan Reines)_
-   [`3cefb9e`](https://github.com/stdlib-js/stdlib/commit/3cefb9eb9d4d70f52f80274ddd57a17c707c06d6) - **feat:** add `nansLike` to namespace _(by Athan Reines)_
-   [`17d522f`](https://github.com/stdlib-js/stdlib/commit/17d522f0eb85a41c1e5e265fdab34cc4b4aa8ffd) - **feat:** add `ndarray/base/nans-like` _(by Athan Reines)_
-   [`dfda2f7`](https://github.com/stdlib-js/stdlib/commit/dfda2f76fffbc7450ba3b7c943787de52c05e7b7) - **docs:** update ToC _(by Athan Reines)_
-   [`2c835da`](https://github.com/stdlib-js/stdlib/commit/2c835dabc4f37afb4f855dec66742d50d14adf32) - **feat:** add `nansLike` to namespace _(by Athan Reines)_
-   [`b9ecb29`](https://github.com/stdlib-js/stdlib/commit/b9ecb2970eedca271688dc7fc12ee2247a43cbf3) - **feat:** add `ndarray/nans-like` _(by Athan Reines)_
-   [`0d5b82a`](https://github.com/stdlib-js/stdlib/commit/0d5b82a1055d8a5fe51eae4011bedf64844fb48e) - **feat:** add `onesLike` to namespace _(by Athan Reines)_
-   [`64a9fda`](https://github.com/stdlib-js/stdlib/commit/64a9fda26a1e5411a439fbcff6b567e7ed1ea6b7) - **feat:** add `ndarray/ones-like` _(by Athan Reines)_
-   [`65f9d6f`](https://github.com/stdlib-js/stdlib/commit/65f9d6fd963809f82e54cdfd06ed15e15b51525e) - **refactor:** align `ndarray/*` errors and remove `namespace` self-ref [(#12102)](https://github.com/stdlib-js/stdlib/pull/12102) _(by Philipp Burckhardt)_
-   [`c77fbd9`](https://github.com/stdlib-js/stdlib/commit/c77fbd9a0ea702e373b40173007fcb4c0639c24e) - **refactor:** align `ndarray/base/diagonal` error message and remove `namespace` self-refs [(#12096)](https://github.com/stdlib-js/stdlib/pull/12096) _(by Philipp Burckhardt, Athan Reines)_
-   [`c534f97`](https://github.com/stdlib-js/stdlib/commit/c534f971488b2a5ebacca4dccf73a9d9b4e09bc7) - **docs:** update namespace table of contents [(#12092)](https://github.com/stdlib-js/stdlib/pull/12092) _(by stdlib-bot)_
-   [`25ae5aa`](https://github.com/stdlib-js/stdlib/commit/25ae5aa59b431b6b562e4fe36b69b3186111af12) - **refactor:** update error message _(by Athan Reines)_
-   [`ca918f8`](https://github.com/stdlib-js/stdlib/commit/ca918f82273615d9785f80d703bcf24391bb516b) - **docs:** update ToC _(by Athan Reines)_
-   [`e38bbc8`](https://github.com/stdlib-js/stdlib/commit/e38bbc844b58b38ccb22be0ee62b0a42aa90fd75) - **feat:** add `transpose` and `toTransposed` to namespace _(by Athan Reines)_
-   [`c541417`](https://github.com/stdlib-js/stdlib/commit/c5414171e07489c15e73b63e8ae437a24118a1f0) - **feat:** add `ndarray/to-transposed` [(#12031)](https://github.com/stdlib-js/stdlib/pull/12031) _(by Muhammad Haris, Athan Reines)_
-   [`5c1463c`](https://github.com/stdlib-js/stdlib/commit/5c1463c8c0240b44991231d5b8b120d78c6d8ad1) - **feat:** add `ndarray/transpose` [(#12030)](https://github.com/stdlib-js/stdlib/pull/12030) _(by Muhammad Haris, Athan Reines)_
-   [`b8d09ca`](https://github.com/stdlib-js/stdlib/commit/b8d09cac262a732b639c44606e0d85f974965085) - **chore:** follow-up corrections for commits merged to develop on 2026-05-10 [(#12052)](https://github.com/stdlib-js/stdlib/pull/12052) _(by Philipp Burckhardt)_
-   [`42c6213`](https://github.com/stdlib-js/stdlib/commit/42c6213a4a37afe7b71ed391eb67f63b3fe3f96d) - **docs:** fix `real`/`imag` import in `ndarray/base/unary-by` [(#12060)](https://github.com/stdlib-js/stdlib/pull/12060) _(by Karan Anand)_
-   [`e64ea31`](https://github.com/stdlib-js/stdlib/commit/e64ea3136aa617d66672f768f280a2023db457fc) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/broadcast-scalar` [(#12048)](https://github.com/stdlib-js/stdlib/pull/12048) _(by Karan Anand, Athan Reines)_
-   [`20df517`](https://github.com/stdlib-js/stdlib/commit/20df51759bde322eb55d2f4eef4b17e99a9eb19c) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/unary-accumulate` [(#12046)](https://github.com/stdlib-js/stdlib/pull/12046) _(by Karan Anand)_
-   [`c5215cc`](https://github.com/stdlib-js/stdlib/commit/c5215cca9085bae13510df122d8637595eb6645d) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/from-scalar` [(#12049)](https://github.com/stdlib-js/stdlib/pull/12049) _(by Karan Anand, Athan Reines)_
-   [`1e326dd`](https://github.com/stdlib-js/stdlib/commit/1e326dd99001c7919f24ad6f477597d14da00b23) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/nullary` [(#12045)](https://github.com/stdlib-js/stdlib/pull/12045) _(by Karan Anand)_
-   [`c61a3e6`](https://github.com/stdlib-js/stdlib/commit/c61a3e6bbdddc67fc7b384e9bf283a34b75fd38f) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/unary-by` [(#12047)](https://github.com/stdlib-js/stdlib/pull/12047) _(by Karan Anand)_
-   [`d4e7085`](https://github.com/stdlib-js/stdlib/commit/d4e708558f65e141de712cec2484c27838df2cd8) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/unary` [(#12044)](https://github.com/stdlib-js/stdlib/pull/12044) _(by Karan Anand)_
-   [`62e29f4`](https://github.com/stdlib-js/stdlib/commit/62e29f41351eef1e64a336c9094d6c8ef2d0749d) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/map` [(#12050)](https://github.com/stdlib-js/stdlib/pull/12050) _(by Karan Anand)_
-   [`051da21`](https://github.com/stdlib-js/stdlib/commit/051da21ec75e0988b7e8ba5d07fb6077629f13ac) - **docs:** improve doctests for complex number typed arrays in `ndarray/base/assign` [(#12051)](https://github.com/stdlib-js/stdlib/pull/12051) _(by Karan Anand)_
-   [`39693af`](https://github.com/stdlib-js/stdlib/commit/39693afb2e34914d2dec876faf3af05390827b6b) - **docs:** improve doctests for complex number typed arrays in `ndarray/from-scalar` [(#12043)](https://github.com/stdlib-js/stdlib/pull/12043) _(by Karan Anand)_
-   [`1674c38`](https://github.com/stdlib-js/stdlib/commit/1674c3865eca607df401b7ccebea4873fba422c0) - **docs:** improve doctests for complex number typed arrays in `ndarray/filter-map` [(#12042)](https://github.com/stdlib-js/stdlib/pull/12042) _(by Karan Anand)_
-   [`0e2b5a5`](https://github.com/stdlib-js/stdlib/commit/0e2b5a5e9dec8520a7e6676876aae915c4b2ab2c) - **feat:** add `descriptor` to namespace _(by Athan Reines)_
-   [`b5d65f3`](https://github.com/stdlib-js/stdlib/commit/b5d65f3863b2d9bcee6f6dbfc53fff58a10380d4) - **feat:** add `ndarray/base/descriptor` _(by Athan Reines)_
-   [`11fb87d`](https://github.com/stdlib-js/stdlib/commit/11fb87dac7ae762d325640afbb400d6aa5fc3736) - **docs:** update namespace table of contents [(#11986)](https://github.com/stdlib-js/stdlib/pull/11986) _(by stdlib-bot)_
-   [`4985313`](https://github.com/stdlib-js/stdlib/commit/4985313d48f7446d5222a1f405b68546cb7c2058) - **docs:** update ToC _(by Athan Reines)_
-   [`851962b`](https://github.com/stdlib-js/stdlib/commit/851962b6ea17e9ac3d0ab09617432121e007a0ed) - **feat:** add `toReversedDimensions` to namespace _(by Athan Reines)_
-   [`b6e7646`](https://github.com/stdlib-js/stdlib/commit/b6e764678401a9a7eb387c0b84f2929299108bab) - **feat:** add `ndarray/to-reversed-dimensions` [(#11981)](https://github.com/stdlib-js/stdlib/pull/11981) _(by Muhammad Haris, Athan Reines)_
-   [`2993e90`](https://github.com/stdlib-js/stdlib/commit/2993e90541c0e9dca7201e822668c8ca026771f1) - **chore:** follow-up fixes [(#11966)](https://github.com/stdlib-js/stdlib/pull/11966) _(by Philipp Burckhardt)_
-   [`405a8c7`](https://github.com/stdlib-js/stdlib/commit/405a8c7059dbe1c313281f0a8db5440f0e08c461) - **refactor:** replace internal utility _(by Athan Reines)_
-   [`aa4c0d6`](https://github.com/stdlib-js/stdlib/commit/aa4c0d6c8b092c7958e9b58714eb45cbf2da9c1c) - **refactor:** replace internal utility _(by Athan Reines)_
-   [`e0a3342`](https://github.com/stdlib-js/stdlib/commit/e0a33421dde2803276ad95491519f8839415d93c) - **feat:** add `outputOrder` to namespace _(by Athan Reines)_
-   [`52bc84e`](https://github.com/stdlib-js/stdlib/commit/52bc84e510174894e39456fc301d1f9045ae444b) - **feat:** add `ndarray/base/output-order` _(by Athan Reines)_
-   [`31c91e5`](https://github.com/stdlib-js/stdlib/commit/31c91e5a0dc350a5c871d05e609340133413f36d) - **refactor:** simplify branching to optimize most common path _(by Athan Reines)_
-   [`ca19780`](https://github.com/stdlib-js/stdlib/commit/ca197805be0fc683e455e6beec112efa69297496) - **test:** add tests _(by Athan Reines)_
-   [`55d22b7`](https://github.com/stdlib-js/stdlib/commit/55d22b7372bc9308ceeee70d202599d8a6897eef) - **docs:** fix description _(by Athan Reines)_
-   [`fbcdce5`](https://github.com/stdlib-js/stdlib/commit/fbcdce5ba59c49bfc26be799ef03371e8294813a) - **feat:** add `consensusOrder` to namespace _(by Athan Reines)_
-   [`b3ec3d3`](https://github.com/stdlib-js/stdlib/commit/b3ec3d3993be5ae78e6da79502d2cabc9eadb2ad) - **feat:** add `ndarray/base/consensus-order` _(by Athan Reines)_
-   [`8ac6900`](https://github.com/stdlib-js/stdlib/commit/8ac69007fbf762b73830254f94edf16ce16799c7) - **feat:** add `toReversedDimensions` to namespace _(by Athan Reines)_
-   [`03405cc`](https://github.com/stdlib-js/stdlib/commit/03405cc777f8b9ac92e9e3629bc58161b7f388ac) - **feat:** add `ndarray/base/to-reversed-dimensions` [(#11955)](https://github.com/stdlib-js/stdlib/pull/11955) _(by Muhammad Haris, Athan Reines)_
-   [`8516750`](https://github.com/stdlib-js/stdlib/commit/851675024a46ddac355e48493759d1e793a1de8a) - **fix:** add missing suffix wrappers [(#11904)](https://github.com/stdlib-js/stdlib/pull/11904) _(by Philipp Burckhardt)_
-   [`86e9aee`](https://github.com/stdlib-js/stdlib/commit/86e9aee4ae52aab8c7b7a1bbf2293da606e7c439) - **docs:** restore section template comments in `ndarray/base/diagonal` and `ndarray/last` [(#11903)](https://github.com/stdlib-js/stdlib/pull/11903) _(by Philipp Burckhardt)_
-   [`738b2c7`](https://github.com/stdlib-js/stdlib/commit/738b2c717eb26b3e374351f754d578f2035aaf20) - **docs:** update namespace table of contents [(#11916)](https://github.com/stdlib-js/stdlib/pull/11916) _(by stdlib-bot)_
-   [`0edd0da`](https://github.com/stdlib-js/stdlib/commit/0edd0dafa26d1c286fcf60de7f42c7f6214e7d87) - **docs:** update ToC _(by Athan Reines)_
-   [`c625170`](https://github.com/stdlib-js/stdlib/commit/c6251708ba16c75c5e7d98d245dc86d7738ebfc1) - **feat:** add `first`, `diagonal`, `reverseDimensions`, and `toUnflattened` to namespace _(by Athan Reines)_
-   [`f1cdb3d`](https://github.com/stdlib-js/stdlib/commit/f1cdb3dc2daa032c75f77b1960375452913a2d3f) - **feat:** add `fillDiagonal` to namespace _(by Athan Reines)_
-   [`4a0c20c`](https://github.com/stdlib-js/stdlib/commit/4a0c20cc6da21d88cf415c3d7e810eeeac670c43) - **docs:** update copy _(by Athan Reines)_
-   [`0710070`](https://github.com/stdlib-js/stdlib/commit/07100701aa7412f1d9eba15ae62511f5a74616ea) - **feat:** add `ndarray/base/fill-diagonal` [(#11913)](https://github.com/stdlib-js/stdlib/pull/11913) _(by Muhammad Haris, Athan Reines)_
-   [`36044b1`](https://github.com/stdlib-js/stdlib/commit/36044b17e4a5cfb74f46eb66e0b8767a86fa5d38) - **feat:** add `ndarray/first` [(#11907)](https://github.com/stdlib-js/stdlib/pull/11907) _(by Muhammad Haris, Athan Reines)_
-   [`5192af7`](https://github.com/stdlib-js/stdlib/commit/5192af79ff02342bed92b48a084f18b9316099e8) - **feat:** add `ndarray/to-unflattened` [(#11891)](https://github.com/stdlib-js/stdlib/pull/11891) _(by Muhammad Haris)_
-   [`02b39b4`](https://github.com/stdlib-js/stdlib/commit/02b39b48e4de069af553e2e599292d3b815056fc) - **feat:** add `ndarray/diagonal` [(#11900)](https://github.com/stdlib-js/stdlib/pull/11900) _(by Muhammad Haris, Athan Reines)_
-   [`60188d9`](https://github.com/stdlib-js/stdlib/commit/60188d95e63c0890f6d2a30e8a813518a2a00ad7) - **feat:** add `ndarray/reverse-dimensions` [(#11910)](https://github.com/stdlib-js/stdlib/pull/11910) _(by Muhammad Haris, Athan Reines)_
-   [`186eaa3`](https://github.com/stdlib-js/stdlib/commit/186eaa37ff742abc21f39fa7517cb87304e88b9b) - **feat:** add `last` to namespace _(by Athan Reines)_
-   [`864053b`](https://github.com/stdlib-js/stdlib/commit/864053bd85bbcdf3a0e113e8289b4e8b00ae8031) - **docs:** update ToC _(by Athan Reines)_
-   [`9e8bb89`](https://github.com/stdlib-js/stdlib/commit/9e8bb89bc03487354d9a6ed8eff2595c6239cb53) - **feat:** add `ndarray/last` [(#11881)](https://github.com/stdlib-js/stdlib/pull/11881) _(by Muhammad Haris, Athan Reines)_
-   [`e8183a7`](https://github.com/stdlib-js/stdlib/commit/e8183a73b1e97d01a85777bcaa15b35676855a9b) - **docs:** update ToC _(by Athan Reines)_
-   [`30a2cc1`](https://github.com/stdlib-js/stdlib/commit/30a2cc1a3fd972f532a853f5a94b68a5fb7e38df) - **feat:** add `diagonal` and `reverseDimensions` to namespace _(by Athan Reines)_
-   [`acd2375`](https://github.com/stdlib-js/stdlib/commit/acd2375e62f7a4691c2cb7a5f30ac3af13d18f26) - **style:** resolve lint error in `ndarray/fancy` [(#11895)](https://github.com/stdlib-js/stdlib/pull/11895) _(by Shivam Thakur, Athan Reines)_
-   [`d0fd1f1`](https://github.com/stdlib-js/stdlib/commit/d0fd1f10228b3cfa94db6c475595925a6b76ffb8) - **docs:** update namespace table of contents [(#11898)](https://github.com/stdlib-js/stdlib/pull/11898) _(by stdlib-bot)_
-   [`632bef3`](https://github.com/stdlib-js/stdlib/commit/632bef35c4b9d42d7707c1f4e6f0b3c9ed002144) - **feat:** add `ndarray/base/diagonal` [(#11851)](https://github.com/stdlib-js/stdlib/pull/11851) _(by Muhammad Haris, Athan Reines)_
-   [`553d9b4`](https://github.com/stdlib-js/stdlib/commit/553d9b4650ce25ef26d7c6e54bbf715f76001cbe) - **feat:** add `ndarray/base/reverse-dimensions` [(#9894)](https://github.com/stdlib-js/stdlib/pull/9894) _(by Muhammad Haris, Athan Reines)_
-   [`498aed4`](https://github.com/stdlib-js/stdlib/commit/498aed42b0cf7323abc97c9d18b76534dc25ee6f) - **refactor:** update error message _(by Athan Reines)_
-   [`987f182`](https://github.com/stdlib-js/stdlib/commit/987f182e475a79dd64b586a5b12af84517238f00) - **docs:** fix heading and disable lint rule [(#11840)](https://github.com/stdlib-js/stdlib/pull/11840) _(by Philipp Burckhardt)_
-   [`4357292`](https://github.com/stdlib-js/stdlib/commit/4357292825d418623c6f92aefc406a854a13fec6) - **docs:** update namespace table of contents [(#11887)](https://github.com/stdlib-js/stdlib/pull/11887) _(by stdlib-bot)_
-   [`7efd598`](https://github.com/stdlib-js/stdlib/commit/7efd598cbd3b40c453e2bcd27ebf142753058547) - **docs:** update ToC _(by Athan Reines)_
-   [`dabdc73`](https://github.com/stdlib-js/stdlib/commit/dabdc73cf7df57d6840f5576b801755cb84497f0) - **docs:** update examples _(by Athan Reines)_
-   [`7c54f16`](https://github.com/stdlib-js/stdlib/commit/7c54f16e5ad8e3bb02fef147a07faf04e4d56e40) - **feat:** add `toRot180` and `toRotl90` to namespace _(by Athan Reines)_
-   [`e34b36c`](https://github.com/stdlib-js/stdlib/commit/e34b36cdedc2287b3eff185f30986cb65bfd6ca5) - **docs:** update namespace table of contents [(#11855)](https://github.com/stdlib-js/stdlib/pull/11855) _(by stdlib-bot, Philipp Burckhardt)_
-   [`6b16c0b`](https://github.com/stdlib-js/stdlib/commit/6b16c0bec485b03bf84f577434163d707e2120a9) - **docs:** update related packages sections [(#11853)](https://github.com/stdlib-js/stdlib/pull/11853) _(by stdlib-bot)_
-   [`e3a873f`](https://github.com/stdlib-js/stdlib/commit/e3a873f246d0b6e2291c6299c7abd82a1eab2399) - **feat:** add `ndarray/to-rot180` [(#11848)](https://github.com/stdlib-js/stdlib/pull/11848) _(by Muhammad Haris)_
-   [`6cda0c6`](https://github.com/stdlib-js/stdlib/commit/6cda0c6d97f586093ca32e101114c718eab9ea2f) - **feat:** add `ndarray/to-rotl90` [(#11847)](https://github.com/stdlib-js/stdlib/pull/11847) _(by Muhammad Haris)_
-   [`ba7a157`](https://github.com/stdlib-js/stdlib/commit/ba7a1573c32d5660eb775e6abc9e1edc74f418bf) - **feat:** add `reinterpretComplex` to namespace _(by Athan Reines)_
-   [`2eb9120`](https://github.com/stdlib-js/stdlib/commit/2eb91207923da61aeee4a77e5cf1d0f408e26715) - **feat:** add `ndarray/base/reinterpret-complex` [(#11779)](https://github.com/stdlib-js/stdlib/pull/11779) _(by Muhammad Haris, Athan Reines)_
-   [`d6b1e3d`](https://github.com/stdlib-js/stdlib/commit/d6b1e3d2286c2ca1044ed87317707ae0be54a351) - **docs:** update namespace table of contents [(#11809)](https://github.com/stdlib-js/stdlib/pull/11809) _(by stdlib-bot)_
-   [`12f7dcb`](https://github.com/stdlib-js/stdlib/commit/12f7dcbaad8d29a310cd04dad98cc1f9518ff36c) - **docs:** update related packages sections [(#11805)](https://github.com/stdlib-js/stdlib/pull/11805) _(by stdlib-bot)_
-   [`0dc62ae`](https://github.com/stdlib-js/stdlib/commit/0dc62ae39a4817ff888e9736c3ea599f6beff4e5) - **build:** replace `eslint-plugin-node` with `eslint-plugin-n` [(#10952)](https://github.com/stdlib-js/stdlib/pull/10952) _(by Philipp Burckhardt, Athan Reines)_
-   [`e7ca25d`](https://github.com/stdlib-js/stdlib/commit/e7ca25d57d77aa8c78ed1f848b3f8f90f48da393) - **feat:** add `unflatten` and `ndarraylike2scalar` to namespace _(by Athan Reines)_
-   [`b5a289b`](https://github.com/stdlib-js/stdlib/commit/b5a289be8b05adcf88b84be696e786859fe88316) - **feat:** add `ndarray/unflatten` [(#11781)](https://github.com/stdlib-js/stdlib/pull/11781) _(by Muhammad Haris, Athan Reines)_
-   [`35051b4`](https://github.com/stdlib-js/stdlib/commit/35051b4cf2f746feafb3673af334b86215d239be) - **feat:** add `ndarray/ndarraylike2scalar` [(#11780)](https://github.com/stdlib-js/stdlib/pull/11780) _(by Muhammad Haris, Athan Reines)_
-   [`10c631c`](https://github.com/stdlib-js/stdlib/commit/10c631c71f13f182aada47303cb5dced6e69bbec) - **feat:** add `toRot90` to namespace _(by Athan Reines)_
-   [`3637eb8`](https://github.com/stdlib-js/stdlib/commit/3637eb8e5767a32f8c5c78682fd6c9aebc0a7b09) - **feat:** add `toRot180` to namespace _(by Athan Reines)_
-   [`37197d9`](https://github.com/stdlib-js/stdlib/commit/37197d9632d9c94987cf1a9e0736e56fb477c76a) - **feat:** add `ndarray/base/to-rot180` [(#11778)](https://github.com/stdlib-js/stdlib/pull/11778) _(by Muhammad Haris)_
-   [`e1c8c4d`](https://github.com/stdlib-js/stdlib/commit/e1c8c4d056e8395586d3134a8192ce1d0d3d3fbf) - **feat:** add `ndarray/to-rot90` [(#11775)](https://github.com/stdlib-js/stdlib/pull/11775) _(by Muhammad Haris, Athan Reines)_
-   [`7442c80`](https://github.com/stdlib-js/stdlib/commit/7442c80a194a19e0784a8093afb743146dd3a668) - **docs:** update namespace table of contents [(#11789)](https://github.com/stdlib-js/stdlib/pull/11789) _(by stdlib-bot, Philipp Burckhardt)_
-   [`ec583b8`](https://github.com/stdlib-js/stdlib/commit/ec583b81d55d0eadcfcb64c23f96966a4bc9224d) - **feat:** add `toRotl90` to namespace _(by Athan Reines)_
-   [`992523c`](https://github.com/stdlib-js/stdlib/commit/992523c21987f7c5134463a373caebcdc2212517) - **feat:** add `rotl90` to namespace _(by Athan Reines)_
-   [`bacb8fa`](https://github.com/stdlib-js/stdlib/commit/bacb8fab250b7b74d8867f103d28b6200bb64261) - **feat:** add `rot180` to namespace _(by Athan Reines)_
-   [`781bf08`](https://github.com/stdlib-js/stdlib/commit/781bf085f9de03c9c3ccbf989d20f20025a77de4) - **feat:** add `ndarray/rot180` [(#11772)](https://github.com/stdlib-js/stdlib/pull/11772) _(by Muhammad Haris, Athan Reines)_
-   [`7c667ac`](https://github.com/stdlib-js/stdlib/commit/7c667ac5c40f8e10bca18a6f07e8653370ce11d8) - **test:** resolve failing test _(by Athan Reines)_
-   [`aab9a13`](https://github.com/stdlib-js/stdlib/commit/aab9a1327da0e6143b0548a9d47c08d1947ddb58) - **fix:** remove assertion _(by Athan Reines)_
-   [`c4e9971`](https://github.com/stdlib-js/stdlib/commit/c4e9971c33c8463e72c440116ca0fa0cfb3f580b) - **feat:** add `ndarray/rotl90` [(#11773)](https://github.com/stdlib-js/stdlib/pull/11773) _(by Muhammad Haris)_
-   [`226ee9d`](https://github.com/stdlib-js/stdlib/commit/226ee9d574db47f41dae9c13cece3c6b47925d78) - **feat:** add `ndarray/base/to-rotl90` [(#11776)](https://github.com/stdlib-js/stdlib/pull/11776) _(by Muhammad Haris)_
-   [`9d3b90d`](https://github.com/stdlib-js/stdlib/commit/9d3b90d4f3464f0aa73a4fcf5ac1eb1dcdf5bf96) - **feat:** add `toRotr90` to namespace _(by Athan Reines)_
-   [`575ae77`](https://github.com/stdlib-js/stdlib/commit/575ae7709faa304df83a96aa99994cd93611835f) - **feat:** add `appendSingletonDimensions` to namespace _(by Athan Reines)_
-   [`44ec734`](https://github.com/stdlib-js/stdlib/commit/44ec734bbf65622c8e5ba4cae897f0f0f19bcd85) - **feat:** add `toRot90` to namespace _(by Athan Reines)_
-   [`5a57084`](https://github.com/stdlib-js/stdlib/commit/5a570843aa35513c4061dda9b45151d406f53ccf) - **feat:** add `ndarray/to-rotr90` [(#11770)](https://github.com/stdlib-js/stdlib/pull/11770) _(by Muhammad Haris, Athan Reines)_
-   [`8cb6c7c`](https://github.com/stdlib-js/stdlib/commit/8cb6c7c7a1d109ec00a04312ecf23532036f45ac) - **feat:** add `ndarray/base/append-singleton-dimensions` [(#11782)](https://github.com/stdlib-js/stdlib/pull/11782) _(by Muhammad Haris, Athan Reines)_
-   [`3ca7c21`](https://github.com/stdlib-js/stdlib/commit/3ca7c2179081a36fa279dbb1e12f8e81d811e997) - **docs:** propagate recent `ndarray/base` comment and note fixes to sibling packages [(#11762)](https://github.com/stdlib-js/stdlib/pull/11762) _(by Philipp Burckhardt)_
-   [`94fc2ce`](https://github.com/stdlib-js/stdlib/commit/94fc2ced847969980cae2241b175f0f9f799658e) - **feat:** add `ndarray/base/to-rot90` [(#11748)](https://github.com/stdlib-js/stdlib/pull/11748) _(by Muhammad Haris, Athan Reines)_
-   [`c88ea56`](https://github.com/stdlib-js/stdlib/commit/c88ea56a2f3acfe5ce345108eb42ea991b689d3f) - **feat:** add `toRotr90` to namespace _(by Athan Reines)_
-   [`465a072`](https://github.com/stdlib-js/stdlib/commit/465a072ec949832752bd1aa2bdb7a3b165e90763) - **feat:** add `ndarray/base/to-rotr90` [(#11747)](https://github.com/stdlib-js/stdlib/pull/11747) _(by Muhammad Haris, Athan Reines)_
-   [`1bb47ae`](https://github.com/stdlib-js/stdlib/commit/1bb47aee4385a96718afb38792d96ec5ec09e7da) - **docs:** fix comment _(by Athan Reines)_
-   [`8c95fbf`](https://github.com/stdlib-js/stdlib/commit/8c95fbf9f000fba1e6a302792a33ac7394262a1c) - **docs:** fix comment _(by Athan Reines)_
-   [`d1f33dc`](https://github.com/stdlib-js/stdlib/commit/d1f33dcee27be7cc4bfb9ddd977497ff21ee8be6) - **docs:** update ToC _(by Athan Reines)_
-   [`bb94409`](https://github.com/stdlib-js/stdlib/commit/bb944095335edac473c0c655d7300228ed856ca5) - **feat:** add `rot90` to namespace _(by Athan Reines)_
-   [`902e522`](https://github.com/stdlib-js/stdlib/commit/902e522762ec678bc548d6a503d5a94046e708f1) - **feat:** add `ndarray/rot90` [(#11705)](https://github.com/stdlib-js/stdlib/pull/11705) _(by Muhammad Haris, Athan Reines)_
-   [`b5fb2f8`](https://github.com/stdlib-js/stdlib/commit/b5fb2f8f0aa00375fa5b53925db763de97933c8f) - **docs:** update notes _(by Athan Reines)_
-   [`40db61d`](https://github.com/stdlib-js/stdlib/commit/40db61db7ca352e3a55a699a010d984fc05f6144) - **chore:** follow-up fixes [(#11721)](https://github.com/stdlib-js/stdlib/pull/11721) _(by Philipp Burckhardt)_
-   [`973f832`](https://github.com/stdlib-js/stdlib/commit/973f8327ee125d0f34d1d168be7511346216f189) - **docs:** update namespace table of contents [(#11738)](https://github.com/stdlib-js/stdlib/pull/11738) _(by stdlib-bot)_
-   [`7c878a8`](https://github.com/stdlib-js/stdlib/commit/7c878a8c3103503f9a2f7782861e3b9ccfeb33e5) - **feat:** add `rot180` to namespace _(by Athan Reines)_
-   [`2a4f2f1`](https://github.com/stdlib-js/stdlib/commit/2a4f2f1edc5a5e3455b9be6a5390120e7b43ff79) - **feat:** add `reinterpretBoolean` to namespace _(by Athan Reines)_
-   [`f226fa6`](https://github.com/stdlib-js/stdlib/commit/f226fa66bbf9772a84b0d23ae2228ae5d56e7656) - **feat:** add `reinterpretComplex64` to namespace _(by Athan Reines)_
-   [`fdae0a5`](https://github.com/stdlib-js/stdlib/commit/fdae0a5ff47f23a9cde10ce84959d607b22b0b3f) - **feat:** add `ndarray/base/rot180` [(#11704)](https://github.com/stdlib-js/stdlib/pull/11704) _(by Muhammad Haris, Athan Reines)_
-   [`af83cc1`](https://github.com/stdlib-js/stdlib/commit/af83cc1f4e6a4db857eecc946d8b922b9ac15318) - **docs:** update description _(by Athan Reines)_
-   [`be023a5`](https://github.com/stdlib-js/stdlib/commit/be023a595aa7a1e537c1bf38bcf66a3acb2bdb41) - **feat:** add `ndarray/base/reinterpret-boolean` [(#11707)](https://github.com/stdlib-js/stdlib/pull/11707) _(by Muhammad Haris, Athan Reines)_
-   [`bf821ca`](https://github.com/stdlib-js/stdlib/commit/bf821ca698340a14342ae1b12b5ea74b339f6adf) - **chore:** propagate recent fixes to sibling packages [(#11696)](https://github.com/stdlib-js/stdlib/pull/11696) _(by Philipp Burckhardt)_
-   [`c1d72a0`](https://github.com/stdlib-js/stdlib/commit/c1d72a00c3832ccd0c0177649767fa291bc2d67a) - **feat:** add `ndarray/base/reinterpret-complex64` [(#11706)](https://github.com/stdlib-js/stdlib/pull/11706) _(by Muhammad Haris)_
-   [`0f62461`](https://github.com/stdlib-js/stdlib/commit/0f62461c976de87b8782e28eceaa89b7f42f89e2) - **docs:** update namespace table of contents [(#11688)](https://github.com/stdlib-js/stdlib/pull/11688) _(by stdlib-bot)_
-   [`5aadc76`](https://github.com/stdlib-js/stdlib/commit/5aadc76d03d8e3c511de2f14131be73dfe118af9) - **bench:** refactor to use string interpolation in `ndarray` [(#11445)](https://github.com/stdlib-js/stdlib/pull/11445) _(by Karan Anand)_
-   [`4a00996`](https://github.com/stdlib-js/stdlib/commit/4a0099621945f4fb17cd8bde8d7375715e309b6e) - **feat:** add `reinterpret-complex128` to namespace _(by Athan Reines)_
-   [`f382177`](https://github.com/stdlib-js/stdlib/commit/f38217702114041731ee1dd0f44afc7d36679704) - **docs:** update ToC _(by Athan Reines)_
-   [`8860b05`](https://github.com/stdlib-js/stdlib/commit/8860b05c83ef17376bfa54b47c2aaa57a92b2fe1) - **feat:** add `rot90` to namespace _(by Athan Reines)_
-   [`ac1d507`](https://github.com/stdlib-js/stdlib/commit/ac1d5075defbd8d150a4102d9bab8b85c66caa68) - **feat:** add `broadcastScalarLike` to namespace _(by Athan Reines)_
-   [`7368bff`](https://github.com/stdlib-js/stdlib/commit/7368bff8ade81ae99638f53ceacc8b5ab5d04c74) - **feat:** add `ndarray/base/rot90` [(#11660)](https://github.com/stdlib-js/stdlib/pull/11660) _(by Muhammad Haris, Athan Reines)_
-   [`82f105c`](https://github.com/stdlib-js/stdlib/commit/82f105ccb1920ec6f48d0af692819a1da40d3b7f) - **feat:** add `ndarray/broadcast-scalar-like` [(#11630)](https://github.com/stdlib-js/stdlib/pull/11630) _(by Muhammad Haris, Athan Reines)_
-   [`b7f85c2`](https://github.com/stdlib-js/stdlib/commit/b7f85c29d4147a1c0194329881eb07ef695ddaee) - **fix:** use correct validation package _(by Athan Reines)_
-   [`1615c51`](https://github.com/stdlib-js/stdlib/commit/1615c51bd03478de8adedf82e5718ea48ecba290) - **feat:** add `ndarray/base/reinterpret-complex128` [(#11629)](https://github.com/stdlib-js/stdlib/pull/11629) _(by Muhammad Haris)_
-   [`59d0640`](https://github.com/stdlib-js/stdlib/commit/59d0640a16660401392d422f98261c2f9c8cb4be) - **docs:** propagate recent fixes to sibling packages [(#11671)](https://github.com/stdlib-js/stdlib/pull/11671) _(by Philipp Burckhardt)_
-   [`869c9da`](https://github.com/stdlib-js/stdlib/commit/869c9da0b2ec6d3a4f9bfd7806a32eeb9d5c973f) - **bench:** fix swapped dtypes in size benchmarks [(#11648)](https://github.com/stdlib-js/stdlib/pull/11648) _(by Philipp Burckhardt)_
-   [`73e7bcf`](https://github.com/stdlib-js/stdlib/commit/73e7bcf003e6ff43f444494447445cb17384ccd4) - **docs:** add dtype section _(by Athan Reines)_
-   [`e01bf06`](https://github.com/stdlib-js/stdlib/commit/e01bf0651d5a7073bc92913e1cd0cadcba8bd75a) - **docs:** update copy _(by Athan Reines)_
-   [`0f96d30`](https://github.com/stdlib-js/stdlib/commit/0f96d3092e11bed46e6cd83efd770c2d6fa77af1) - **docs:** update namespace table of contents [(#11637)](https://github.com/stdlib-js/stdlib/pull/11637) _(by stdlib-bot, Philipp Burckhardt)_
-   [`1ab30a1`](https://github.com/stdlib-js/stdlib/commit/1ab30a16866d523544f06017e56a70e68d9933cf) - **feat:** add `rotl90` to namespace _(by Athan Reines)_
-   [`9ef9c56`](https://github.com/stdlib-js/stdlib/commit/9ef9c56b8d3fccad2b75d4f4316f7a99fa5bc660) - **feat:** add `ndarray/base/rotl90` [(#11633)](https://github.com/stdlib-js/stdlib/pull/11633) _(by Muhammad Haris)_
-   [`2672e84`](https://github.com/stdlib-js/stdlib/commit/2672e84fbdd07c44dfd4b6c0fca31e7f4695d247) - **docs:** update toc _(by Athan Reines)_
-   [`3b2c72e`](https://github.com/stdlib-js/stdlib/commit/3b2c72e1a3a24bdba3702b64269cab622481e240) - **feat:** add `rotr90` to namespace _(by Athan Reines)_
-   [`f756fa1`](https://github.com/stdlib-js/stdlib/commit/f756fa1beaad4aa5b7961b61c19c0d866f0e5cbf) - **docs:** update note _(by Athan Reines)_
-   [`c2c401e`](https://github.com/stdlib-js/stdlib/commit/c2c401e37ffad15d7a1638dc6b148d6a671e418a) - **docs:** update note _(by Athan Reines)_
-   [`a44f4d3`](https://github.com/stdlib-js/stdlib/commit/a44f4d395d772927cb9f6435b939580d4c4ad783) - **feat:** add `ndarray/rotr90` [(#11631)](https://github.com/stdlib-js/stdlib/pull/11631) _(by Muhammad Haris, Athan Reines)_
-   [`59ef54e`](https://github.com/stdlib-js/stdlib/commit/59ef54e322f02dc4cfacb0b1ff98d5869341a33c) - **docs:** organize functions _(by Athan Reines)_
-   [`6117db9`](https://github.com/stdlib-js/stdlib/commit/6117db9a02e613a5a5dc02e2d948c1d900c93739) - **feat:** add `hconcat` to namespace _(by Athan Reines)_
-   [`50e53a1`](https://github.com/stdlib-js/stdlib/commit/50e53a18d36e39662e7bf8f69e720f5df5cc9df1) - **feat:** add `ndarray/hconcat` [(#11583)](https://github.com/stdlib-js/stdlib/pull/11583) _(by Muhammad Haris)_
-   [`aaa6e06`](https://github.com/stdlib-js/stdlib/commit/aaa6e06422092ba41c57fc3dfb2a8b833edd0163) - **feat:** add `vconcat` to namespace _(by Athan Reines)_
-   [`560eaba`](https://github.com/stdlib-js/stdlib/commit/560eaba74ab49beef39d2cc8c4cdda08d5c1060f) - **feat:** add `ndarray/vconcat` [(#11581)](https://github.com/stdlib-js/stdlib/pull/11581) _(by Muhammad Haris)_
-   [`35634a8`](https://github.com/stdlib-js/stdlib/commit/35634a8d15e49b92e562a9c6cd8361b988c8ced2) - **bench:** refactor to use string interpolation in `@stdlib/ndarray/base` [(#11433)](https://github.com/stdlib-js/stdlib/pull/11433) _(by Karan Anand)_
-   [`e08ef82`](https://github.com/stdlib-js/stdlib/commit/e08ef82b7c3646523071400cbe2d82542b46efce) - **docs:** remove stray `err` handling in examples and enable lint rule [(#11556)](https://github.com/stdlib-js/stdlib/pull/11556) _(by Philipp Burckhardt)_
-   [`103a35d`](https://github.com/stdlib-js/stdlib/commit/103a35d6da977625e0c040b224ef1766ba0e5ae8) - **style:** enable lint rule _(by Athan Reines)_
-   [`84d7a1f`](https://github.com/stdlib-js/stdlib/commit/84d7a1f44c1127dfc9c22b7132d1166d1a96c64b) - **docs:** update namespace table of contents [(#11562)](https://github.com/stdlib-js/stdlib/pull/11562) _(by stdlib-bot, Philipp Burckhardt)_
-   [`3a73d93`](https://github.com/stdlib-js/stdlib/commit/3a73d932e39d6603c57d8e62de4aba731ffa2fba) - **docs:** update notes _(by Athan Reines)_
-   [`bbac071`](https://github.com/stdlib-js/stdlib/commit/bbac07144b6a85eb308745484ad491ce45bcd0f8) - **feat:** add `atleast1d`, `atleast2d`, and `atleast3d` to namespace _(by Athan Reines)_
-   [`7352d14`](https://github.com/stdlib-js/stdlib/commit/7352d144ee581fe70403014ce705c1463a23e171) - **feat:** add `rowcat` to namespace _(by Athan Reines)_
-   [`7633424`](https://github.com/stdlib-js/stdlib/commit/7633424ed747388a8b509d88a890372486c96aa3) - **feat:** add `ndarray/base/atleast3d` [(#11548)](https://github.com/stdlib-js/stdlib/pull/11548) _(by Muhammad Haris)_
-   [`7d01b62`](https://github.com/stdlib-js/stdlib/commit/7d01b625eefc60a1044b721a3cf619b70b2bcbfd) - **feat:** add `ndarray/base/atleast1d` [(#11540)](https://github.com/stdlib-js/stdlib/pull/11540) _(by Muhammad Haris)_
-   [`f0ac25a`](https://github.com/stdlib-js/stdlib/commit/f0ac25a6707662e3d5903146f6bcf47a74daa029) - **feat:** add `ndarray/base/atleast2d` [(#11541)](https://github.com/stdlib-js/stdlib/pull/11541) _(by Muhammad Haris)_
-   [`b0cffa6`](https://github.com/stdlib-js/stdlib/commit/b0cffa6efa0aa05fa53e54874ad1523caa66f773) - **feat:** add `ndarray/rowcat` [(#11535)](https://github.com/stdlib-js/stdlib/pull/11535) _(by Muhammad Haris, Athan Reines)_
-   [`5e89f8b`](https://github.com/stdlib-js/stdlib/commit/5e89f8b25d48b08a844cbb05f943de3c3121f0d0) - **docs:** improve doctests for ndarray instances in `ndaray/iter/stacks` [(#11539)](https://github.com/stdlib-js/stdlib/pull/11539) _(by Uday Kakade, Athan Reines)_
-   [`07bcff6`](https://github.com/stdlib-js/stdlib/commit/07bcff64aac9d1c61b327b8986bbf34e1643b0ba) - **refactor:** import method directly _(by Athan Reines)_
-   [`c4ace9d`](https://github.com/stdlib-js/stdlib/commit/c4ace9d015730f6552a6994c34b5ea8d5480e9e5) - **refactor:** create read-only views _(by Athan Reines)_
-   [`414d61b`](https://github.com/stdlib-js/stdlib/commit/414d61b8adf854cfa4582bd9659c760b03bc40a7) - **feat:** add `colcat` to namespace _(by Athan Reines)_
-   [`648e90d`](https://github.com/stdlib-js/stdlib/commit/648e90d07d66f130eca610f79242ceea902f9e10) - **feat:** add `ndarray/colcat` [(#11527)](https://github.com/stdlib-js/stdlib/pull/11527) _(by Muhammad Haris)_
-   [`80e9b07`](https://github.com/stdlib-js/stdlib/commit/80e9b07afb5318780a47d362a34e4ee41b39cd81) - **feat:** add `trues`, `falses`, and `tile` to namespace _(by Athan Reines)_
-   [`909028f`](https://github.com/stdlib-js/stdlib/commit/909028f730cd82c58cfbdb635ebc602e907ba956) - **feat:** add `ndarray/base/trues` [(#11528)](https://github.com/stdlib-js/stdlib/pull/11528) _(by Muhammad Haris)_
-   [`85543bf`](https://github.com/stdlib-js/stdlib/commit/85543bf5fd13e8014bfa2b81ce950f5172d4d4b0) - **feat:** add `ndarray/base/falses` [(#11529)](https://github.com/stdlib-js/stdlib/pull/11529) _(by Muhammad Haris)_
-   [`a12ba0a`](https://github.com/stdlib-js/stdlib/commit/a12ba0a26b7e11e99b04627e57a1dd2f21ca4ad0) - **feat:** add `ndarray/base/tile` [(#11499)](https://github.com/stdlib-js/stdlib/pull/11499) _(by Muhammad Haris, Athan Reines)_
-   [`2505815`](https://github.com/stdlib-js/stdlib/commit/25058156cf7b1138c5c33209a5143100c376b46d) - **docs:** update namespace table of contents [(#11520)](https://github.com/stdlib-js/stdlib/pull/11520) _(by stdlib-bot)_
-   [`3af178c`](https://github.com/stdlib-js/stdlib/commit/3af178cc07862b3070234245f015a4bdc8370acb) - **style:** use single quotes for require calls [(#11516)](https://github.com/stdlib-js/stdlib/pull/11516) _(by Philipp Burckhardt)_
-   [`5426e50`](https://github.com/stdlib-js/stdlib/commit/5426e503c7239b8672e8f2c9621ec0dfc9dcf391) - **docs:** improve doctests for ndarray instances in `ndarray/to-reversed` [(#11506)](https://github.com/stdlib-js/stdlib/pull/11506) _(by Uday Kakade, Athan Reines)_
-   [`448abe7`](https://github.com/stdlib-js/stdlib/commit/448abe7364d055ee1f0e069276024ad9fec9c179) - **docs:** improve doctests for ndarray instances in `ndarray/reverse` [(#11508)](https://github.com/stdlib-js/stdlib/pull/11508) _(by Uday Kakade)_
-   [`4c6c7a1`](https://github.com/stdlib-js/stdlib/commit/4c6c7a13a022fb679e9f7793ce06b06674b21956) - **docs:** improve doctests for ndarray instances in `ndarray/base/reverse` [(#11509)](https://github.com/stdlib-js/stdlib/pull/11509) _(by Uday Kakade)_
-   [`c1376cb`](https://github.com/stdlib-js/stdlib/commit/c1376cb9550a82c5c2377a7c97f1ce4a59ea141a) - **docs:** improve doctests for ndarray instances in `ndarray/base/to-reversed` [(#11511)](https://github.com/stdlib-js/stdlib/pull/11511) _(by Uday Kakade)_
-   [`6d6b9d4`](https://github.com/stdlib-js/stdlib/commit/6d6b9d42d8904ca49fb55e2ca464780573886aa0) - **bench:** refactor to use string interpolation in `@stdlib/ndarray` [(#11446)](https://github.com/stdlib-js/stdlib/pull/11446) _(by Karan Anand)_
-   [`13ec30d`](https://github.com/stdlib-js/stdlib/commit/13ec30d69ff91423504ba76bf5de59b0322ff8db) - **bench:** refactor to use string interpolation in `@stdlib/ndarray/base` [(#11435)](https://github.com/stdlib-js/stdlib/pull/11435) _(by Karan Anand)_
-   [`ad3f046`](https://github.com/stdlib-js/stdlib/commit/ad3f04667c2cc32b6e749d8b08259afecff3f1e8) - **bench:** refactor to use string interpolation in `@stdlib/ndarray/base` [(#11434)](https://github.com/stdlib-js/stdlib/pull/11434) _(by Karan Anand)_
-   [`97fd5b7`](https://github.com/stdlib-js/stdlib/commit/97fd5b7de7e74e99e0ffb4ccd27c5ae555aa02cb) - **feat:** add `toUnflattened` to namespace _(by Athan Reines)_
-   [`737511b`](https://github.com/stdlib-js/stdlib/commit/737511bad0cbe580a8771094f13ef75fd8975f01) - **feat:** add `ndarray/base/to-unflattened` [(#11493)](https://github.com/stdlib-js/stdlib/pull/11493) _(by Muhammad Haris)_
-   [`3609aed`](https://github.com/stdlib-js/stdlib/commit/3609aedbb47d90fa656da6e159f8dba6c3333cf7) - **docs:** improve doctests for ndarray instances in `ndarray/with` [(#11476)](https://github.com/stdlib-js/stdlib/pull/11476) _(by Uday Kakade)_
-   [`36e8e4b`](https://github.com/stdlib-js/stdlib/commit/36e8e4be9c05de181d5e69f7a0f4b689d27c3f35) - **docs:** update namespace table of contents [(#11448)](https://github.com/stdlib-js/stdlib/pull/11448) _(by stdlib-bot)_
-   [`4f9ef0a`](https://github.com/stdlib-js/stdlib/commit/4f9ef0a54ec0f9e065ea8ab3b514128d3c3adef1) - **bench:** refactor to use string interpolation in `@stdlib/ndarray/base` [(#11429)](https://github.com/stdlib-js/stdlib/pull/11429) _(by Karan Anand)_
-   [`886ad4c`](https://github.com/stdlib-js/stdlib/commit/886ad4c592bb63614a1aedc2f6db0895eb737a01) - **feat:** add `fullBy` to namespace _(by Athan Reines)_
-   [`7353aa8`](https://github.com/stdlib-js/stdlib/commit/7353aa8cd76a9e27f13092e40a556c49b0df231e) - **feat:** add `ndarray/base/full-by` [(#11310)](https://github.com/stdlib-js/stdlib/pull/11310) _(by Muhammad Haris, Athan Reines)_
-   [`08b7638`](https://github.com/stdlib-js/stdlib/commit/08b76385da8c244e4256e361e4b0d717966642cb) - **feat:** add `unflatten` to namespace _(by Athan Reines)_
-   [`63c4c05`](https://github.com/stdlib-js/stdlib/commit/63c4c057c630dc607b336c37e1cfc4b5e6ceac3d) - **feat:** add `ndarray/base/unflatten` [(#10706)](https://github.com/stdlib-js/stdlib/pull/10706) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`5795b39`](https://github.com/stdlib-js/stdlib/commit/5795b39e0f0f1d7ccae3ea1ed43809b7ff78b77d) - **fix:** determine layout based on physical layout _(by Athan Reines)_
-   [`c20c5d6`](https://github.com/stdlib-js/stdlib/commit/c20c5d602a0f897e86d7fbd83180fec84c535984) - **fix:** determine layout based on physical layout _(by Athan Reines)_
-   [`ef49a3e`](https://github.com/stdlib-js/stdlib/commit/ef49a3e72514684846fcf77b42c084e080ad5902) - **feat:** add `removeSingletonDimensions` to namespace _(by Athan Reines)_
-   [`c7633e9`](https://github.com/stdlib-js/stdlib/commit/c7633e9c62c55e333ad23d7f240fcab45fd25d98) - **feat:** add `ndarray/remove-singleton-dimensions` [(#10807)](https://github.com/stdlib-js/stdlib/pull/10807) _(by Muhammad Haris, stdlib-bot)_
-   [`843db97`](https://github.com/stdlib-js/stdlib/commit/843db97a005833d8362c60da9a0326eca5aad1b8) - **docs:** update namespace table of contents [(#11358)](https://github.com/stdlib-js/stdlib/pull/11358) _(by stdlib-bot)_
-   [`b7a9481`](https://github.com/stdlib-js/stdlib/commit/b7a9481c3d78c1b7fa004038fd6c26ea0d604f79) - **test:** address failing tests _(by Athan Reines)_
-   [`3cdc9a7`](https://github.com/stdlib-js/stdlib/commit/3cdc9a7d5b1d8c703e01f93f3a796e6b6858bcad) - **chore:** fix JavaScript lint errors [(#10710)](https://github.com/stdlib-js/stdlib/pull/10710) _(by Partha Das)_
-   [`35566af`](https://github.com/stdlib-js/stdlib/commit/35566af0add64775e60422fd16e50e1bec3947e7) - **docs:** fix C examples in READMEs [(#11229)](https://github.com/stdlib-js/stdlib/pull/11229) _(by anee3, Athan Reines)_
-   [`08f3a13`](https://github.com/stdlib-js/stdlib/commit/08f3a134dbfc9a1fee91a1d4074ae44a0e32674d) - **chore:** fix EditorConfig lint errors [(#11328)](https://github.com/stdlib-js/stdlib/pull/11328) _(by Guneet Gill)_
-   [`d6065f1`](https://github.com/stdlib-js/stdlib/commit/d6065f1af58925d59d168fe786ccdb2ccf3a8df0) - **chore:** fix C lint errors [(#11348)](https://github.com/stdlib-js/stdlib/pull/11348) _(by Guneet Gill, Athan Reines)_
-   [`3a4c3c1`](https://github.com/stdlib-js/stdlib/commit/3a4c3c1c8985cdd90373832b303a818d8e42785d) - **feat:** add `rotr90` to namespace _(by Athan Reines)_
-   [`cda31f5`](https://github.com/stdlib-js/stdlib/commit/cda31f53eb384a004a50c4249cb6e7d0795285d5) - **feat:** add `ndarray/base/rotr90` [(#11030)](https://github.com/stdlib-js/stdlib/pull/11030) _(by Muhammad Haris, Athan Reines)_
-   [`3df3c24`](https://github.com/stdlib-js/stdlib/commit/3df3c244943b00841d3abd5ac75c2a42e848c492) - **style:** remove empty line _(by Athan Reines)_
-   [`801907f`](https://github.com/stdlib-js/stdlib/commit/801907f3df34913321d0f977117114fbb1bcb618) - **style:** remove empty line _(by Athan Reines)_
-   [`8bac83f`](https://github.com/stdlib-js/stdlib/commit/8bac83f2664cdc3a7023421d7ab583c9d8b3b1eb) - **docs:** update examples _(by Athan Reines)_
-   [`a04c190`](https://github.com/stdlib-js/stdlib/commit/a04c1901314a04f6edee35ac2dfcebb4275a9811) - **chore:** fix C lint errors [(#11335)](https://github.com/stdlib-js/stdlib/pull/11335) _(by Geo Daoyu, Athan Reines)_
-   [`e47ee45`](https://github.com/stdlib-js/stdlib/commit/e47ee4551cf19ad584361fb80c9eed84ff9ea792) - **fix:** resolve bugs, docs, and JSDoc type errors [(#11337)](https://github.com/stdlib-js/stdlib/pull/11337) _(by Philipp Burckhardt)_
-   [`d1a105c`](https://github.com/stdlib-js/stdlib/commit/d1a105c74fb2d139c4e6aba1b4aee6188c2aea64) - **test:** update tests to align with increased specificity _(by Athan Reines)_
-   [`d4710cd`](https://github.com/stdlib-js/stdlib/commit/d4710cd4279abf2e1e8383ce0e1bfbfadf4b609a) - **fix:** improve type specificity with overloads _(by Athan Reines)_
-   [`142964b`](https://github.com/stdlib-js/stdlib/commit/142964bca2c6774129f0807bcb9786ebc373646d) - **feat:** refactor declarations to satisfy TS's structural typing _(by Athan Reines)_
-   [`f52054e`](https://github.com/stdlib-js/stdlib/commit/f52054eb695447bf801c822da2e86bfb36a28699) - **docs:** fix comments _(by Athan Reines)_
-   [`ef8dc22`](https://github.com/stdlib-js/stdlib/commit/ef8dc22cb842e83aa870936e525bfcc3cd47473c) - **refactor:** use already defined variable _(by Athan Reines)_
-   [`acd37d9`](https://github.com/stdlib-js/stdlib/commit/acd37d96627bf8febcdc2668e5f5ba2a1fd17c55) - **refactor:** use already defined variable _(by Athan Reines)_
-   [`d2a810a`](https://github.com/stdlib-js/stdlib/commit/d2a810a7a940c8182ed3c9870cf26cb901091e89) - **refactor:** use already defined variable _(by Athan Reines)_
-   [`89a6d62`](https://github.com/stdlib-js/stdlib/commit/89a6d62754b818bc87f80800443b1d65a40c41dd) - **refactor:** use already defined variable _(by Athan Reines)_
-   [`e45d3fc`](https://github.com/stdlib-js/stdlib/commit/e45d3fc18c0eea98593e3edfe0d3c2970e02b81d) - **refactor:** use already defined variable _(by Athan Reines)_
-   [`9457f9f`](https://github.com/stdlib-js/stdlib/commit/9457f9f060948f55ed3355c649a456d2267fd8b6) - **refactor:** add support for ancillary ndarray arguments having trailing dimensions _(by Athan Reines)_
-   [`1a45821`](https://github.com/stdlib-js/stdlib/commit/1a458218a5e319ee00c0d3ddb4e065ad64edef4c) - **docs:** update examples to use accessor functions _(by Athan Reines)_
-   [`e835a44`](https://github.com/stdlib-js/stdlib/commit/e835a4459def3255aa112790371508f6d9b7d16b) - **docs:** update examples to use accessor functions _(by Athan Reines)_
-   [`887f9ca`](https://github.com/stdlib-js/stdlib/commit/887f9caca4ebe0bca507718b2f0ac26f063298c3) - **docs:** update examples and benchmarks _(by Athan Reines)_
-   [`c13dd70`](https://github.com/stdlib-js/stdlib/commit/c13dd703daff4a5893dac860a78fe6e0631e68ec) - **refactor:** normalize dtypes to enums to reduce memory consumption and speed-up comparisons _(by Athan Reines)_
-   [`2041e12`](https://github.com/stdlib-js/stdlib/commit/2041e12c968c4bd6f4a4f051271aacaa65727a6d) - **docs:** ensure support for dtype instances and update examples _(by Athan Reines)_
-   [`88a7c4d`](https://github.com/stdlib-js/stdlib/commit/88a7c4de78c60740018a7038279248e48a2019cc) - **refactor:** add support for ancillary ndarray arguments having trailing dimensions _(by Athan Reines)_
-   [`9929838`](https://github.com/stdlib-js/stdlib/commit/99298389ec07331f424d4a8ed570d974d7ad3c44) - **refactor:** add support for ancillary ndarray arguments having trailing dimensions _(by Athan Reines)_
-   [`ed8da6f`](https://github.com/stdlib-js/stdlib/commit/ed8da6f296e6031ef298cbeeb03ee121fdf0d0a7) - **refactor:** add support for ancillary ndarray arguments having trailing dimensions _(by Athan Reines)_
-   [`94e56f0`](https://github.com/stdlib-js/stdlib/commit/94e56f0ce160c8d5409fd7750ff42c4249704e5c) - **refactor:** add support for ancillary ndarray arguments having trailing dimensions _(by Athan Reines)_
-   [`07462e4`](https://github.com/stdlib-js/stdlib/commit/07462e494d3442559bb88d713009f50f9130b33e) - **refactor:** support ancillary ndarray arguments with trailing dimensions _(by Athan Reines)_
-   [`686981c`](https://github.com/stdlib-js/stdlib/commit/686981c226ea4589c3fc53ef0b1c8c3ccfc70809) - **refactor:** move assignment expression _(by Athan Reines)_
-   [`16c408d`](https://github.com/stdlib-js/stdlib/commit/16c408d950173630d6d458987f0d4d0a5e0c9f3e) - **docs:** fix copy _(by Athan Reines)_
-   [`c8df03c`](https://github.com/stdlib-js/stdlib/commit/c8df03cfe4cb5362cfff5f981aff4c0abc6d0e5a) - **refactor:** add support for ancilliary ndarrays which decompose into subarrays _(by Athan Reines)_
-   [`da18a82`](https://github.com/stdlib-js/stdlib/commit/da18a821cb5b0e559658144a92a9fc1876d7345e) - **style:** reorder declarations _(by Athan Reines)_
-   [`bb0baff`](https://github.com/stdlib-js/stdlib/commit/bb0baff5acc1fbfa5f34b31045dde2ebd123c140) - **docs:** update namespace table of contents [(#11322)](https://github.com/stdlib-js/stdlib/pull/11322) _(by stdlib-bot)_
-   [`cdb2bb5`](https://github.com/stdlib-js/stdlib/commit/cdb2bb52a947ce276bc00e331f003dfeb14ec204) - **refactor:** normalize dtypes to enums to reduce memory consumption and speed-up comparisons _(by Athan Reines)_
-   [`8aae193`](https://github.com/stdlib-js/stdlib/commit/8aae19336b0cba0e5f7c35fd1fe792bc1264f907) - **docs:** update example and documented parameter types _(by Athan Reines)_
-   [`660d15d`](https://github.com/stdlib-js/stdlib/commit/660d15d41bad15389df2e9a1e591592ce54932b9) - **docs:** update example and documented parameter types _(by Athan Reines)_
-   [`26f1d6e`](https://github.com/stdlib-js/stdlib/commit/26f1d6e9227859c18102b50a0021ccf6d1963a1f) - **docs:** update example _(by Athan Reines)_
-   [`4d67d66`](https://github.com/stdlib-js/stdlib/commit/4d67d66c98fe74d756b277266e5f4fdabaae3039) - **docs:** update example _(by Athan Reines)_
-   [`edc94eb`](https://github.com/stdlib-js/stdlib/commit/edc94ebd0008c174362864f2fea40cefac495635) - **refactor:** add support for dtype instances and reduce memory requirements _(by Athan Reines)_
-   [`408c8be`](https://github.com/stdlib-js/stdlib/commit/408c8be00cf7c2139a5ff2dbab966db756d95944) - **refactor:** add support for dtype instances and reduce memory requirements _(by Athan Reines)_
-   [`aac0a2b`](https://github.com/stdlib-js/stdlib/commit/aac0a2be45cc8c0d70542b91d4ac3a958ea4881d) - **feat:** add `ndarray2string` to namespace _(by Athan Reines)_
-   [`47e4985`](https://github.com/stdlib-js/stdlib/commit/47e4985d18efb25b0fc00c6818fccdf547c9113e) - **feat:** add `ndarray/to-string` [(#10899)](https://github.com/stdlib-js/stdlib/pull/10899) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`a467bf0`](https://github.com/stdlib-js/stdlib/commit/a467bf0083da8f346611e53a684a78212f76d426) - **chore:** fix typos and incorrect test values [(#11270)](https://github.com/stdlib-js/stdlib/pull/11270) _(by Philipp Burckhardt)_
-   [`2db5404`](https://github.com/stdlib-js/stdlib/commit/2db5404d6a12f2d0c20fb61a5ce047daea72ea3f) - **refactor:** improve type specificity and use accessors for resolving ndarray meta data _(by Athan Reines)_
-   [`8dbfe60`](https://github.com/stdlib-js/stdlib/commit/8dbfe608b990c4e12c729daa01489de8f6b56ac3) - **feat:** add support for dtype instances _(by Athan Reines)_
-   [`3c6b016`](https://github.com/stdlib-js/stdlib/commit/3c6b01628169badc19aed4201cb66a5265c5d378) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`2bc2d8b`](https://github.com/stdlib-js/stdlib/commit/2bc2d8b3568550581f6574843480eccd40c7589a) - **test:** use accessors to resolve ndarray meta data _(by Athan Reines)_
-   [`29648e3`](https://github.com/stdlib-js/stdlib/commit/29648e3c22b94656db3d56f822718f5860dfba9d) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`b9709d8`](https://github.com/stdlib-js/stdlib/commit/b9709d8608a4cbfc6e5af6f293e5263708ae3430) - **test:** use accessors to resolve ndarray meta data _(by Athan Reines)_
-   [`24fe5a1`](https://github.com/stdlib-js/stdlib/commit/24fe5a1e1528667d2229445b1d9e5b4116225509) - **test:** explicitly serialize return value to a string _(by Athan Reines)_
-   [`a73a430`](https://github.com/stdlib-js/stdlib/commit/a73a430f8cf1e69a6bda08d1a4441b8985ef56ec) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`7ab721b`](https://github.com/stdlib-js/stdlib/commit/7ab721ba37db35ef62c6b658ba6ddeef4f8bff64) - **test:** use accessor functions for accessing ndarray meta data _(by Athan Reines)_
-   [`1c769c9`](https://github.com/stdlib-js/stdlib/commit/1c769c983b0a4197ba30c9372568e03af00e9c00) - **test:** use accessors for retrieving ndarray meta data _(by Athan Reines)_
-   [`06b39a8`](https://github.com/stdlib-js/stdlib/commit/06b39a8dce95540bd60183f40f7afe51a0affdc7) - **refactor:** update to accommodate dtype instances _(by Athan Reines)_
-   [`ba129b3`](https://github.com/stdlib-js/stdlib/commit/ba129b35eed5099aece6caa686c3794e9a6b08b5) - **docs:** update namespace table of contents [(#11198)](https://github.com/stdlib-js/stdlib/pull/11198) _(by stdlib-bot)_
-   [`a0169bc`](https://github.com/stdlib-js/stdlib/commit/a0169bcfc0d05ac94c206ac5d6d0a898ec304463) - **docs:** remove unused `ndarray2array` requires from README usage examples [(#11194)](https://github.com/stdlib-js/stdlib/pull/11194) _(by Philipp Burckhardt)_
-   [`3bf34ec`](https://github.com/stdlib-js/stdlib/commit/3bf34ec6df7f894f7cbee125eb3f655ebb2d6a4e) - **chore:** fix typos, grammar, and minor issues across multiple packages [(#11167)](https://github.com/stdlib-js/stdlib/pull/11167) _(by Philipp Burckhardt)_
-   [`28d3e7d`](https://github.com/stdlib-js/stdlib/commit/28d3e7d6b05b312ebf14896cb0d8593902e443cb) - **feat:** update `ndarray/base` TypeScript declarations [(#11166)](https://github.com/stdlib-js/stdlib/pull/11166) _(by stdlib-bot)_
-   [`762f410`](https://github.com/stdlib-js/stdlib/commit/762f410098b29afa3823ab1191553101db0dcead) - **fix:** correct grammar in ndarray type test comments [(#11154)](https://github.com/stdlib-js/stdlib/pull/11154) _(by Matt Van Horn)_
-   [`364e294`](https://github.com/stdlib-js/stdlib/commit/364e294fbd4ebd149d86b8f7996da4b00b6c6b3b) - **feat:** add `nulls` to namespace _(by Athan Reines)_
-   [`f1ab973`](https://github.com/stdlib-js/stdlib/commit/f1ab9738a81b32e0bcd49a2661b0023bbc4ca84f) - **feat:** add `nans` to namespace _(by Athan Reines)_
-   [`751b29f`](https://github.com/stdlib-js/stdlib/commit/751b29f4675e211127d6b24211d9bf655bcbac2c) - **feat:** add `ndarray/base/nans` [(#11144)](https://github.com/stdlib-js/stdlib/pull/11144) _(by Muhammad Haris, Athan Reines)_
-   [`7d2950a`](https://github.com/stdlib-js/stdlib/commit/7d2950a6283b33a6020a6d7622e1c31228876fdf) - **feat:** add `ndarray/base/nulls` [(#11145)](https://github.com/stdlib-js/stdlib/pull/11145) _(by Muhammad Haris, Athan Reines)_
-   [`569131f`](https://github.com/stdlib-js/stdlib/commit/569131f478009cf40b7c3810ac6b1a084634283d) - **feat:** update `ndarray/base` TypeScript declarations [(#11149)](https://github.com/stdlib-js/stdlib/pull/11149) _(by stdlib-bot)_
-   [`4b2a4ab`](https://github.com/stdlib-js/stdlib/commit/4b2a4ab1c67f6ce6df86e03c93f3d7ccd9382b70) - **feat:** update `ndarray` TypeScript declarations [(#11150)](https://github.com/stdlib-js/stdlib/pull/11150) _(by stdlib-bot)_
-   [`475f496`](https://github.com/stdlib-js/stdlib/commit/475f4962d86ed3c562800dce759c958a52e6a15e) - **feat:** add `ones` to namespace _(by Athan Reines)_
-   [`ded14cf`](https://github.com/stdlib-js/stdlib/commit/ded14cff1642c79ac122cc05b65e911cc24ec2ac) - **feat:** add `ndarray/ones` _(by Athan Reines)_
-   [`bbd8f0e`](https://github.com/stdlib-js/stdlib/commit/bbd8f0eec8d6d52201d7706a349fdb9cac737d9c) - **refactor:** avoid unnecessary offset calculation _(by Athan Reines)_
-   [`8d3124d`](https://github.com/stdlib-js/stdlib/commit/8d3124d525abb511f0257649bfc4e0bf6c0ce87b) - **docs:** add comment _(by Athan Reines)_
-   [`372443f`](https://github.com/stdlib-js/stdlib/commit/372443fe38ff5fac2c1a5214593e4aecbf7e3096) - **refactor:** more strictly enforce dtype and shape constraints and handle dtype instances _(by Athan Reines)_
-   [`ff1c6e2`](https://github.com/stdlib-js/stdlib/commit/ff1c6e2ff7d740b54dab525047eb5d7786854276) - **docs:** update docs and examples to accommodate dtype instances _(by Athan Reines)_
-   [`8112cea`](https://github.com/stdlib-js/stdlib/commit/8112cea1ed134b3070555a08d76ffb7b334f58ef) - **refactor:** remove overloads and use generic _(by Athan Reines)_
-   [`8b2b591`](https://github.com/stdlib-js/stdlib/commit/8b2b591c7511b405d069d9c4361ea3cfd796c4c6) - **refactor:** remove unnecessary offset calculation _(by Athan Reines)_
-   [`15b0d66`](https://github.com/stdlib-js/stdlib/commit/15b0d6624fb1dcbfb63b43291354c1ef6fbbd75b) - **refactor:** remove unnecessary offset calculation _(by Athan Reines)_
-   [`f759b2b`](https://github.com/stdlib-js/stdlib/commit/f759b2b5ed4db16f35f0544fb65ed38a957f9f7b) - **refactor:** remove overloads and use generic _(by Athan Reines)_
-   [`e00d73a`](https://github.com/stdlib-js/stdlib/commit/e00d73a3cb8c5355a46771ed5630d178e25ec0f4) - **feat:** add `onesLike` to namespace _(by Athan Reines)_
-   [`d200536`](https://github.com/stdlib-js/stdlib/commit/d200536a79672d3a31022f894a63acdf08b79159) - **feat:** add `ndarray/base/ones-like` _(by Athan Reines)_
-   [`60e78d4`](https://github.com/stdlib-js/stdlib/commit/60e78d484b31ca96b47f36c260db2620bd40f555) - **docs:** update `ndarray` TypeScript declarations [(#11132)](https://github.com/stdlib-js/stdlib/pull/11132) _(by stdlib-bot)_
-   [`baef022`](https://github.com/stdlib-js/stdlib/commit/baef0223f86db141fa6a1dabc15ec6c5fa2f0f59) - **feat:** update `ndarray/base` TypeScript declarations [(#11131)](https://github.com/stdlib-js/stdlib/pull/11131) _(by stdlib-bot)_
-   [`ae72f8e`](https://github.com/stdlib-js/stdlib/commit/ae72f8e7910cbfd1a0204bedd7f46bff23c74aa0) - **test:** use corrected expected type for `complex64` tests _(by Athan Reines)_
-   [`2a1517f`](https://github.com/stdlib-js/stdlib/commit/2a1517fe8ee92381e9db01cab5f99241c542a6fc) - **test:** use correct expected type in complex64 tests for `ndarray/base/ones` _(by Philipp Burckhardt)_
-   [`7d9c0c0`](https://github.com/stdlib-js/stdlib/commit/7d9c0c0427c6e9cfc3e54df9d3156faaa88cbcc4) - **docs:** update docs and examples to accommodate dtype instances _(by Athan Reines)_
-   [`77ef712`](https://github.com/stdlib-js/stdlib/commit/77ef7127db1f600331d726a36030958f5f4a5283) - **refactor:** remove unnecessary check _(by Athan Reines)_
-   [`6bc548b`](https://github.com/stdlib-js/stdlib/commit/6bc548bc2b0550f3c3721a1ab3e7ff2c75c392f6) - **refactor:** more strictly impose dtype and shape constraints _(by Athan Reines)_
-   [`4413f82`](https://github.com/stdlib-js/stdlib/commit/4413f826f8d2a9ba684498d4c723cfd371016a2e) - **docs:** update type _(by Athan Reines)_
-   [`67a3171`](https://github.com/stdlib-js/stdlib/commit/67a3171ca94556942939b0c3fcecb2494e28d920) - **style:** disable lint rule _(by Athan Reines)_
-   [`755d111`](https://github.com/stdlib-js/stdlib/commit/755d111baf2fff9689e94540174e3c4189622806) - **refactor:** more strictly enforce shape constraints _(by Athan Reines)_
-   [`ec6b646`](https://github.com/stdlib-js/stdlib/commit/ec6b64660490ae835e6991f53d1fb3db9985d499) - **fix:** ensure support for \"generic\" ndarrays _(by Athan Reines)_
-   [`6294d07`](https://github.com/stdlib-js/stdlib/commit/6294d0745d99cf7a3d70772bd0bd625ce5abd7ca) - **refactor:** enforce dtype constraints _(by Athan Reines)_
-   [`802937f`](https://github.com/stdlib-js/stdlib/commit/802937ffc4468994b1456d9685766894c3fc67e4) - **refactor:** avoid unnecessary offset calculation _(by Athan Reines)_
-   [`b1dea8f`](https://github.com/stdlib-js/stdlib/commit/b1dea8f62ef00472658f628c3c2927e46ae4ad82) - **refactor:** enforce dtype constraints _(by Athan Reines)_
-   [`01c5fe8`](https://github.com/stdlib-js/stdlib/commit/01c5fe8bb5d36b645584402df9f7ec6298de10b6) - **docs:** update examples and docs to accommodate dtype instances _(by Athan Reines)_
-   [`2f38ba6`](https://github.com/stdlib-js/stdlib/commit/2f38ba6131bab259ecee5ad42d6793bde0c213b3) - **refactor:** avoid unnecessary offset calculation _(by Athan Reines)_
-   [`91e532c`](https://github.com/stdlib-js/stdlib/commit/91e532cf02003c24e6ee03c0d60d24b32169df4e) - **feat:** add `ones` to namespace _(by Athan Reines)_
-   [`78bcb59`](https://github.com/stdlib-js/stdlib/commit/78bcb5902c6120dfcf9e8472a6ce8c3d4f61968f) - **feat:** add `ndarray/base/ones` _(by Athan Reines)_
-   [`5173151`](https://github.com/stdlib-js/stdlib/commit/5173151500a9e3781c617de1037ba92f1c860d79) - **style:** remove empty line _(by Athan Reines)_
-   [`b2562b0`](https://github.com/stdlib-js/stdlib/commit/b2562b0ba49ec1c6d05809c2e2bbb725a9fb38a5) - **docs:** update example _(by Athan Reines)_
-   [`f44463a`](https://github.com/stdlib-js/stdlib/commit/f44463a257a9c70c3b0baa84168bcb1f10cd438e) - **docs:** update examples and docs to accommodate dtype instances _(by Athan Reines)_
-   [`9dbe58b`](https://github.com/stdlib-js/stdlib/commit/9dbe58b69db750318766dc0b96813199560135f1) - **docs:** update examples and docs to accommodate dtype instances _(by Athan Reines)_
-   [`b0b7d75`](https://github.com/stdlib-js/stdlib/commit/b0b7d753dfa54d45970e34fde995e77cc3e75df9) - **docs:** fix copy _(by Athan Reines)_
-   [`d9a5e08`](https://github.com/stdlib-js/stdlib/commit/d9a5e081c5376c8688ffd96f29dec0e135cb123c) - **docs:** update namespace table of contents [(#11114)](https://github.com/stdlib-js/stdlib/pull/11114) _(by stdlib-bot)_
-   [`90b1d08`](https://github.com/stdlib-js/stdlib/commit/90b1d08d97ae2d4db68836796d38f486d62d6610) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`b6cd4ce`](https://github.com/stdlib-js/stdlib/commit/b6cd4ce12c9a6a123963dca5e8b8bd9647f2ac47) - **feat:** update `ndarray/base` TypeScript declarations [(#11113)](https://github.com/stdlib-js/stdlib/pull/11113) _(by stdlib-bot)_
-   [`0a0d966`](https://github.com/stdlib-js/stdlib/commit/0a0d966d4d29db076510cabadc79aa66a037ec28) - **feat:** add `full` to namespace _(by Athan Reines)_
-   [`204c9d9`](https://github.com/stdlib-js/stdlib/commit/204c9d9ac9befd22cce40a0f9b6db373dd6d62df) - **feat:** add `ndarray/base/full` [(#11017)](https://github.com/stdlib-js/stdlib/pull/11017) _(by Loay Ahmed, Athan Reines, stdlib-bot)_
-   [`647e0b1`](https://github.com/stdlib-js/stdlib/commit/647e0b1fd6fbf9e5b1c0d704c6a0621f23f71acd) - **refactor:** use scalar assign utility _(by Athan Reines)_
-   [`af91b63`](https://github.com/stdlib-js/stdlib/commit/af91b6343883ad338f02e4930bae849b10c36cf8) - **feat:** add `assignScalar` to namespace _(by Athan Reines)_
-   [`9cdcdaa`](https://github.com/stdlib-js/stdlib/commit/9cdcdaa02def03413192fa975055590f4179c766) - **feat:** add `ndarray/base/assign-scalar` [(#11029)](https://github.com/stdlib-js/stdlib/pull/11029) _(by Muhammad Haris, Athan Reines)_
-   [`14c965b`](https://github.com/stdlib-js/stdlib/commit/14c965b29381f98952ea871a0971c2d7d9072f5f) - **bench:** refactor to use string interpolation in `ndarray/vector/ctor` [(#11076)](https://github.com/stdlib-js/stdlib/pull/11076) _(by Partha Das)_
-   [`c53a29f`](https://github.com/stdlib-js/stdlib/commit/c53a29fc1e8048c4a4454d7a806d7ea1d2e6f326) - **test:** add test case for accessor array buffers _(by Athan Reines)_
-   [`0b89951`](https://github.com/stdlib-js/stdlib/commit/0b89951e22829e302f05d948ac8391d6300a39ea) - **fix:** serialize the data type to a string and add comment _(by Athan Reines)_
-   [`d02089a`](https://github.com/stdlib-js/stdlib/commit/d02089a716cf72e62eb60d54f909f0b439a05196) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`18f1915`](https://github.com/stdlib-js/stdlib/commit/18f191560f9322727ee126619e9e083187b64821) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`a4a5a00`](https://github.com/stdlib-js/stdlib/commit/a4a5a0071775e446d59fb7eb2553e850f1a84b26) - **bench:** refactor to use string interpolation in `ndarray/base/assign` [(#11019)](https://github.com/stdlib-js/stdlib/pull/11019) _(by Partha Das)_
-   [`da4d88c`](https://github.com/stdlib-js/stdlib/commit/da4d88c64f605abb92f06579bbc166cec7cea45d) - **feat:** update `ndarray` TypeScript declarations [(#11084)](https://github.com/stdlib-js/stdlib/pull/11084) _(by stdlib-bot)_
-   [`57fc70a`](https://github.com/stdlib-js/stdlib/commit/57fc70a07288fadf02ca0a17dea505e677683c7d) - **docs:** update namespace table of contents [(#11085)](https://github.com/stdlib-js/stdlib/pull/11085) _(by stdlib-bot)_
-   [`a4cd958`](https://github.com/stdlib-js/stdlib/commit/a4cd958c7412f5275d5034cbfb6166ffe57462b0) - **bench:** refactor to use string interpolation in `ndarray/base/find` [(#11059)](https://github.com/stdlib-js/stdlib/pull/11059) _(by Partha Das)_
-   [`fad9fc8`](https://github.com/stdlib-js/stdlib/commit/fad9fc89959999bfcd881845cf831d90fb41f7fc) - **bench:** refactor to use string interpolation in `ndarray/base/fill` [(#11058)](https://github.com/stdlib-js/stdlib/pull/11058) _(by Partha Das)_
-   [`dd9e9c9`](https://github.com/stdlib-js/stdlib/commit/dd9e9c96f105f5abd240a575545ea6ba1a3e204c) - **bench:** refactor to use string interpolation in `ndarray/shift` [(#11073)](https://github.com/stdlib-js/stdlib/pull/11073) _(by Partha Das)_
-   [`3491dcf`](https://github.com/stdlib-js/stdlib/commit/3491dcff5f7dd2e56caab6e3f4cb4ed6460cb577) - **bench:** refactor to use string interpolation in `ndarray/fill` [(#11074)](https://github.com/stdlib-js/stdlib/pull/11074) _(by Partha Das)_
-   [`d2332f0`](https://github.com/stdlib-js/stdlib/commit/d2332f05feb48661bca9ab0058834ef29f396d23) - **bench:** refactor to use string interpolation in `ndarray/slice` [(#11075)](https://github.com/stdlib-js/stdlib/pull/11075) _(by Partha Das)_
-   [`3ea6462`](https://github.com/stdlib-js/stdlib/commit/3ea64620014043e0a7404296510739c3a4a3a08d) - **bench:** refactor to use string interpolation in `ndarray/includes` [(#11077)](https://github.com/stdlib-js/stdlib/pull/11077) _(by Partha Das)_
-   [`826071a`](https://github.com/stdlib-js/stdlib/commit/826071af85401abe59ef8c6eb687224b4e374ce8) - **bench:** fix missing arguments _(by Athan Reines)_
-   [`b1b1a64`](https://github.com/stdlib-js/stdlib/commit/b1b1a64876a554c2d77c9f4fbc96daa5e0d3f90e) - **docs:** update example _(by Athan Reines)_
-   [`0f753ef`](https://github.com/stdlib-js/stdlib/commit/0f753ef8b2aeb203c314accd37af63c551dfdfad) - **refactor:** use string interpolation _(by Athan Reines)_
-   [`2de635b`](https://github.com/stdlib-js/stdlib/commit/2de635b53a4366fbcc55f5c648871fd3a59f0b99) - **feat:** add `ndarray2localeString` to namespace _(by Athan Reines)_
-   [`ebd5886`](https://github.com/stdlib-js/stdlib/commit/ebd5886f97aef9dad8daf7df0d850882a767ca6b) - **fix:** preserve formatting of original string serialization and rename internal files _(by Athan Reines)_
-   [`42656f4`](https://github.com/stdlib-js/stdlib/commit/42656f425904ee6bb2608459bc6be406cd8e827f) - **feat:** add `ndarray/to-locale-string` [(#10898)](https://github.com/stdlib-js/stdlib/pull/10898) _(by Muhammad Haris, Athan Reines)_
-   [`25e5ccb`](https://github.com/stdlib-js/stdlib/commit/25e5ccb8759c3f7b409e58454fafb52cc8c89394) - **bench:** refactor to use string interpolation in `ndarray/base/ndarraylike2ndarray` [(#11060)](https://github.com/stdlib-js/stdlib/pull/11060) _(by Partha Das)_
-   [`f5c5dfa`](https://github.com/stdlib-js/stdlib/commit/f5c5dfaf00b470450be52e27649c745019b61aa3) - **bench:** refactor to use string interpolation in `ndarray/base/pop` [(#11061)](https://github.com/stdlib-js/stdlib/pull/11061) _(by Partha Das)_
-   [`16f3ebe`](https://github.com/stdlib-js/stdlib/commit/16f3ebefefdfedb0a98d276312d35a8e6de2d195) - **bench:** refactor to use string interpolation in `ndarray/base/reverse` [(#11062)](https://github.com/stdlib-js/stdlib/pull/11062) _(by Partha Das)_
-   [`a0084e4`](https://github.com/stdlib-js/stdlib/commit/a0084e42e84516d1b9031ce2994e8694a294b92f) - **bench:** refactor to use string interpolation in `ndarray/base/buffer-ctors` [(#11038)](https://github.com/stdlib-js/stdlib/pull/11038) _(by Partha Das)_
-   [`075d798`](https://github.com/stdlib-js/stdlib/commit/075d7989c15119545bb4474ac5674b92073f5ddf) - **bench:** refactor to use string interpolation in `ndarray/base/assert/has-equal-shape` [(#11039)](https://github.com/stdlib-js/stdlib/pull/11039) _(by Partha Das)_
-   [`d597c1d`](https://github.com/stdlib-js/stdlib/commit/d597c1d7b7dcb6b9a8d30e93b0042b61b0b2f130) - **feat:** update `ndarray` TypeScript declarations [(#11048)](https://github.com/stdlib-js/stdlib/pull/11048) _(by stdlib-bot)_
-   [`23887f6`](https://github.com/stdlib-js/stdlib/commit/23887f6a96dbba2fd988205a9db15aafad49d3a1) - **docs:** update namespace table of contents [(#11049)](https://github.com/stdlib-js/stdlib/pull/11049) _(by stdlib-bot)_
-   [`02c34bc`](https://github.com/stdlib-js/stdlib/commit/02c34bcc0cdd0ebba2f0fc8c311534aebf1ede2a) - **feat:** add `everyBy` to namespace _(by Athan Reines)_
-   [`37969ad`](https://github.com/stdlib-js/stdlib/commit/37969adc28a67964a680c4205775d12383d02938) - **feat:** add `ndarray/every-by` [(#11012)](https://github.com/stdlib-js/stdlib/pull/11012) _(by Muhammad Haris)_
-   [`c412a6e`](https://github.com/stdlib-js/stdlib/commit/c412a6efedf30e63a34d2ac7850bd69fc89e6f48) - **feat:** add `toFlippedud` to namespace _(by Athan Reines)_
-   [`12cbc6b`](https://github.com/stdlib-js/stdlib/commit/12cbc6bfe422012e85e51affa6411c6779251d5e) - **feat:** add `toFlippedlr` to namespace _(by Athan Reines)_
-   [`1df171f`](https://github.com/stdlib-js/stdlib/commit/1df171ff8d9df70a0c7ea21a2b1b4fc3c71cd4c8) - **feat:** add `ndarray/to-flippedud` [(#11031)](https://github.com/stdlib-js/stdlib/pull/11031) _(by Muhammad Haris)_
-   [`6f315ad`](https://github.com/stdlib-js/stdlib/commit/6f315ad87f17870b81b176846bec718057ddadf6) - **bench:** refactor to use string interpolation in `ndarray/base/binary` [(#11018)](https://github.com/stdlib-js/stdlib/pull/11018) _(by Partha Das)_
-   [`5a84c39`](https://github.com/stdlib-js/stdlib/commit/5a84c39850bf22552f8ab108d4cc3255a3a0cdf6) - **bench:** refactor to use string interpolation in `ndarray/base/buffer` [(#11020)](https://github.com/stdlib-js/stdlib/pull/11020) _(by Partha Das)_
-   [`a1f8442`](https://github.com/stdlib-js/stdlib/commit/a1f8442b4ed11aceb97c2b5e6e7e8fdc18d8317b) - **feat:** add `ndarray/to-flippedlr` [(#11016)](https://github.com/stdlib-js/stdlib/pull/11016) _(by Muhammad Haris, Athan Reines)_
-   [`eab49ad`](https://github.com/stdlib-js/stdlib/commit/eab49ad435f6080ec28a8fbb75de4d9520bdd7e4) - **fix:** ensure support for elements which are null or undefined _(by Athan Reines)_
-   [`7f1f9ca`](https://github.com/stdlib-js/stdlib/commit/7f1f9cae7096b100fb0d2fafdb6822545bd0489a) - **test:** fix missing argument in TypeScript test _(by Philipp Burckhardt)_
-   [`5ff8528`](https://github.com/stdlib-js/stdlib/commit/5ff852828a9f5d0388ef386f039649d95987252d) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`98b02ad`](https://github.com/stdlib-js/stdlib/commit/98b02adb85c1a0644510dddd2fab2c1b6b61c2eb) - **feat:** update `ndarray/base` TypeScript declarations [(#10584)](https://github.com/stdlib-js/stdlib/pull/10584) _(by stdlib-bot)_
-   [`615352c`](https://github.com/stdlib-js/stdlib/commit/615352c15e1b9342f9f0a9834bc03412013b5e56) - **docs:** update namespace table of contents [(#10586)](https://github.com/stdlib-js/stdlib/pull/10586) _(by stdlib-bot, Philipp Burckhardt)_
-   [`96cd05f`](https://github.com/stdlib-js/stdlib/commit/96cd05f68ec3cb1836e7d357241b90d7d3fb5b8b) - **bench:** refactor to use string interpolation in `ndarray/slice-dimension-to` [(#10523)](https://github.com/stdlib-js/stdlib/pull/10523) _(by Sagar Ratna Chaudhary, Athan Reines)_
-   [`b77641d`](https://github.com/stdlib-js/stdlib/commit/b77641d288f89a5333abf07b421cf54e575c5d03) - **feat:** update `ndarray/base` TypeScript declarations [(#10558)](https://github.com/stdlib-js/stdlib/pull/10558) _(by stdlib-bot)_
-   [`2db642e`](https://github.com/stdlib-js/stdlib/commit/2db642edf40e64407f05bcffcb3f0cdae718f8aa) - **feat:** update `ndarray` TypeScript declarations [(#10560)](https://github.com/stdlib-js/stdlib/pull/10560) _(by stdlib-bot)_
-   [`2cc758b`](https://github.com/stdlib-js/stdlib/commit/2cc758b7e8b6e3a713cadbabd6d13ad635cb2fcd) - **docs:** update namespace table of contents [(#10561)](https://github.com/stdlib-js/stdlib/pull/10561) _(by stdlib-bot)_
-   [`f7bad8d`](https://github.com/stdlib-js/stdlib/commit/f7bad8d512bc207e4e25ed18a15b43a6e98540aa) - **test:** update test _(by Athan Reines)_
-   [`663e715`](https://github.com/stdlib-js/stdlib/commit/663e715df67c0008b1d807e55a4555e54bf8d5ef) - **test:** update test _(by Athan Reines)_
-   [`93406df`](https://github.com/stdlib-js/stdlib/commit/93406df6ffbb6494062605352b7df9c05694c81d) - **test:** add missing tests _(by Athan Reines)_
-   [`f91aca6`](https://github.com/stdlib-js/stdlib/commit/f91aca6650536cb46c7b4c41bd05a2a37e0fe475) - **feat:** add `maybeBroadcastArrayExceptDimensions` to namespace _(by Athan Reines)_
-   [`5324e96`](https://github.com/stdlib-js/stdlib/commit/5324e9618a4b8688b4792ccceb146b348d9a9f2f) - **feat:** add `ndarray/base/maybe-broadcast-array-except-dimensions` [(#10413)](https://github.com/stdlib-js/stdlib/pull/10413) _(by Muhammad Haris, Athan Reines)_
-   [`f10a6aa`](https://github.com/stdlib-js/stdlib/commit/f10a6aaf98c37bb630ac75e1a50dd0bd4a0eb417) - **fix:** ensure unique indices _(by Athan Reines)_
-   [`9df924b`](https://github.com/stdlib-js/stdlib/commit/9df924b5f0b773c8b06d06b40e54dee75059ce08) - **feat:** add writable parameter support to `ndarray/base/transpose` (#10474) [(#10474)](https://github.com/stdlib-js/stdlib/pull/10474) _(by Muhammad Haris, Athan Reines)_
-   [`e947540`](https://github.com/stdlib-js/stdlib/commit/e947540a4e87841d7bf140094e20b2768250de11) - **feat:** add writable parameter to `ndarray/base/remove-singleton-dimensions` [(#9667)](https://github.com/stdlib-js/stdlib/pull/9667) _(by Muhammad Haris, Athan Reines)_
-   [`e9054b2`](https://github.com/stdlib-js/stdlib/commit/e9054b2892ab8d483449efd9b78aaed53c6fcb2b) - **docs:** add note _(by Athan Reines)_
-   [`e5af570`](https://github.com/stdlib-js/stdlib/commit/e5af57010dbb7c873ea46afe2662c8ceb44ac637) - **feat:** add `atleastnd` to namespace _(by Athan Reines)_
-   [`53caca8`](https://github.com/stdlib-js/stdlib/commit/53caca808d0b9aad069992056c6fe64b0c780e8f) - **feat:** add `ndarray/base/atleastnd` [(#10422)](https://github.com/stdlib-js/stdlib/pull/10422) _(by Muhammad Haris, Athan Reines)_
-   [`8e51991`](https://github.com/stdlib-js/stdlib/commit/8e519911fa82286c82b696e058c5da2fba071c3e) - **style:** revert style changes _(by Athan Reines)_
-   [`965c4b9`](https://github.com/stdlib-js/stdlib/commit/965c4b9341f4a3b721a06bfd5c48e1393b5ab59d) - **chore:** fix JavaScript lint errors [(#10380)](https://github.com/stdlib-js/stdlib/pull/10380) _(by Bhargav Dabhade)_
-   [`7eb18f2`](https://github.com/stdlib-js/stdlib/commit/7eb18f24166f78119540ec88e652e5643a5d2518) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`9221bdb`](https://github.com/stdlib-js/stdlib/commit/9221bdb56bac8544a387c8b8f74ae69ae5ec2961) - **feat:** add `toTransposed` to namespace _(by Athan Reines)_
-   [`5606366`](https://github.com/stdlib-js/stdlib/commit/560636601a3ebbc74e58ba18752ba832c3548215) - **feat:** add `ndarray/base/to-transposed` [(#10499)](https://github.com/stdlib-js/stdlib/pull/10499) _(by Muhammad Haris, Athan Reines)_
-   [`01a25b3`](https://github.com/stdlib-js/stdlib/commit/01a25b340fc172d9754d027cc09330e0be32babb) - **feat:** add `unflattenShape` to namespace _(by Athan Reines)_
-   [`4049c73`](https://github.com/stdlib-js/stdlib/commit/4049c7358fb474ef3b7c3f1a1dc94206c37fd105) - **feat:** add `ndarray/base/unflatten-shape` [(#10441)](https://github.com/stdlib-js/stdlib/pull/10441) _(by Muhammad Haris, Athan Reines)_
-   [`0d32b1b`](https://github.com/stdlib-js/stdlib/commit/0d32b1b98dc0bf319b6330e9535e2a3ba0980adf) - **feat:** add `toReversedDimension` to namespace _(by Athan Reines)_
-   [`287c085`](https://github.com/stdlib-js/stdlib/commit/287c08582a945209e4b6da083fbd8102b8bf8321) - **feat:** add `ndarray/to-reversed-dimension` [(#10058)](https://github.com/stdlib-js/stdlib/pull/10058) _(by Muhammad Haris, Athan Reines)_
-   [`e7a30dc`](https://github.com/stdlib-js/stdlib/commit/e7a30dcc468a1db97d78ae16cea85090a13d5fac) - **feat:** add `broadcastScalar` to namespace _(by Athan Reines)_
-   [`6bc5ee5`](https://github.com/stdlib-js/stdlib/commit/6bc5ee550629c3aaae7687630c315d607c185ba9) - **feat:** add `ndarray/broadcast-scalar` [(#9916)](https://github.com/stdlib-js/stdlib/pull/9916) _(by Muhammad Haris, Athan Reines)_
-   [`e8b00ab`](https://github.com/stdlib-js/stdlib/commit/e8b00abfb7e1a012c9df982553c6ede3f6b261d9) - **feat:** add `unshift` to namespace _(by Athan Reines)_
-   [`d703ebd`](https://github.com/stdlib-js/stdlib/commit/d703ebd30fb8f62c7e3718074648bb901de0c267) - **feat:** add `spreadDimensions` to namespace _(by Athan Reines)_
-   [`853269d`](https://github.com/stdlib-js/stdlib/commit/853269d40f022bbeb9dfb3b751ec9e3da769e1db) - **feat:** add `some` to namespace _(by Athan Reines)_
-   [`e4dc41b`](https://github.com/stdlib-js/stdlib/commit/e4dc41b5cb957c29d5035de9f1a03b23596f5df2) - **feat:** add `push` to namespace _(by Athan Reines)_
-   [`2b44a14`](https://github.com/stdlib-js/stdlib/commit/2b44a14f3e9320f09189749176998ed6ce21d459) - **feat:** add `prependSingletonDimensions` to namespace _(by Athan Reines)_
-   [`6438f89`](https://github.com/stdlib-js/stdlib/commit/6438f8920f0cdbb525f7b1a1b4c818806e48da2b) - **feat:** add `flipud` to namespace _(by Athan Reines)_
-   [`5a4177b`](https://github.com/stdlib-js/stdlib/commit/5a4177bef249b76469c6cd06218acf33e72762d5) - **feat:** add `fliplr` to namespace _(by Athan Reines)_
-   [`9a7bd40`](https://github.com/stdlib-js/stdlib/commit/9a7bd407645ceeac99c6ac8bf46a905dad66739d) - **feat:** add `flattenFromBy` to namespace _(by Athan Reines)_
-   [`f53b521`](https://github.com/stdlib-js/stdlib/commit/f53b521efeef869b0ef0ccf07e878bdeaa2fed12) - **feat:** add `findLast` to namespace _(by Athan Reines)_
-   [`39c40c5`](https://github.com/stdlib-js/stdlib/commit/39c40c569825bc185a8e8a802452ed1ebaed7ece) - **feat:** add `concat1d` to namespace _(by Athan Reines)_
-   [`78d37a0`](https://github.com/stdlib-js/stdlib/commit/78d37a025058a2260ccfe38ff5ead8ab9e09af3e) - **feat:** add `scalar2ndarrayLike` to namespace _(by Athan Reines)_
-   [`9bdd54a`](https://github.com/stdlib-js/stdlib/commit/9bdd54a97d6458edeb891ac49cbcffa86470e354) - **docs:** update description _(by Athan Reines)_
-   [`2b0c11f`](https://github.com/stdlib-js/stdlib/commit/2b0c11f5339edc83e5de241d702230e73552136d) - **feat:** add `ndarray/from-scalar-like` [(#9940)](https://github.com/stdlib-js/stdlib/pull/9940) _(by Muhammad Haris, Athan Reines)_
-   [`793a38c`](https://github.com/stdlib-js/stdlib/commit/793a38c29f31677807e0cf6748f1ca54fbbef4ec) - **feat:** add `toLocaleString` method to `ndarray/base/ctor` [(#9435)](https://github.com/stdlib-js/stdlib/pull/9435) _(by Muhammad Haris, Athan Reines)_
-   [`a7bf4ae`](https://github.com/stdlib-js/stdlib/commit/a7bf4aec94324369038c58bc51206f9397e59e16) - **bench:** refactor to use string interpolation in `ndarray/zeros-like` [(#10366)](https://github.com/stdlib-js/stdlib/pull/10366) _(by Shubham)_
-   [`6a0008d`](https://github.com/stdlib-js/stdlib/commit/6a0008d0315752288d76406de68fbcdc3b3015e5) - **bench:** refactor to use string interpolation in `ndarray/zeros` [(#10369)](https://github.com/stdlib-js/stdlib/pull/10369) _(by Shubham)_
-   [`0ae8a91`](https://github.com/stdlib-js/stdlib/commit/0ae8a917f3759d3228e59c3945b348398a21c7b7) - **docs:** remove extra empty line [(#10168)](https://github.com/stdlib-js/stdlib/pull/10168) _(by stdlib-bot)_
-   [`c34c46b`](https://github.com/stdlib-js/stdlib/commit/c34c46b17469f73663378429eca8dba95dbf1dcd) - **bench:** refactor to use string interpolation in `ndarray/array` [(#10193)](https://github.com/stdlib-js/stdlib/pull/10193) _(by Shubham)_
-   [`805412f`](https://github.com/stdlib-js/stdlib/commit/805412fecd7227470a7fb28606c94f00d1e7538e) - **docs:** update `ndarray/base` TypeScript declarations [(#10021)](https://github.com/stdlib-js/stdlib/pull/10021) _(by stdlib-bot)_
-   [`9696b4d`](https://github.com/stdlib-js/stdlib/commit/9696b4d2af500640e8fdd5f76a499248e3f2f17a) - **docs:** update namespace table of contents [(#10022)](https://github.com/stdlib-js/stdlib/pull/10022) _(by stdlib-bot)_
-   [`7b69002`](https://github.com/stdlib-js/stdlib/commit/7b69002e03bd424815f80e156e0994f150e80175) - **feat:** ensure support for non-string dtypes and update tests to use functional accessors _(by Athan Reines)_
-   [`4794f9e`](https://github.com/stdlib-js/stdlib/commit/4794f9e933b2f3375daa7d74d856dd8af79ce5ea) - **test:** use functional accessors and ensure support for non-string dtypes _(by Athan Reines)_
-   [`91a321e`](https://github.com/stdlib-js/stdlib/commit/91a321e84c6925239d651a2b9824a2c4aa3a23ee) - **chore:** clean-up and allow non-string dtypes _(by Athan Reines)_
-   [`3762b83`](https://github.com/stdlib-js/stdlib/commit/3762b83d30536b528ba17199d81f9da0b3c09cf6) - **refactor:** reduce duplication _(by Athan Reines)_
-   [`302f85f`](https://github.com/stdlib-js/stdlib/commit/302f85fd95665bfac64102e17641dc54eb59898f) - **test:** use functional accessors and update examples _(by Athan Reines)_
-   [`aa9da1e`](https://github.com/stdlib-js/stdlib/commit/aa9da1e984009479baafb731970c49c0e2b0d423) - **feat:** update `ndarray/base` TypeScript declarations [(#9935)](https://github.com/stdlib-js/stdlib/pull/9935) _(by stdlib-bot)_
-   [`a87bde4`](https://github.com/stdlib-js/stdlib/commit/a87bde4102c9e3637ab02b18b39de03815e8d927) - **docs:** update namespace table of contents [(#9938)](https://github.com/stdlib-js/stdlib/pull/9938) _(by stdlib-bot)_
-   [`5ff04ce`](https://github.com/stdlib-js/stdlib/commit/5ff04cee55e8b5665706a925f9455b072b859684) - **docs:** update notes _(by Philipp Burckhardt)_
-   [`640d00d`](https://github.com/stdlib-js/stdlib/commit/640d00d5567707d2dcef81f1e6fafbdb947b6eab) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`b6a0e1f`](https://github.com/stdlib-js/stdlib/commit/b6a0e1f3b0044a068a51acd7cd1352ab0f8e4a60) - **bench:** fix call signature _(by Athan Reines)_
-   [`3d21748`](https://github.com/stdlib-js/stdlib/commit/3d2174821f71a70dbb3052da07e0a3b3f6dfbaa0) - **feat:** add function to return the index offset in units of elements _(by Athan Reines)_
-   [`dd45a8f`](https://github.com/stdlib-js/stdlib/commit/dd45a8fcec70ba4716ec67606a448721a723f54b) - **feat:** add function to return a dimension stride in units of elements _(by Athan Reines)_
-   [`b00ba84`](https://github.com/stdlib-js/stdlib/commit/b00ba84689ed039d0896209f94716c187cd6cccb) - **feat:** add function for returning the number of bytes per ndarray element _(by Athan Reines)_
-   [`cf38d87`](https://github.com/stdlib-js/stdlib/commit/cf38d87a6820408d2ec054cbf0e20561e8352deb) - **refactor:** rename `stdlib_ndarray_bytelength` to `stdlib_ndarray_byte_length` _(by Athan Reines)_
-   [`40c30fb`](https://github.com/stdlib-js/stdlib/commit/40c30fb11f3c1b99e073b5a2aa217bce452c3402) - **docs:** fix type _(by Athan Reines)_
-   [`46c8d0e`](https://github.com/stdlib-js/stdlib/commit/46c8d0eb953a8bd39e4486a93d65aca6c45af934) - **docs:** fix examples _(by Athan Reines)_
-   [`9d7f220`](https://github.com/stdlib-js/stdlib/commit/9d7f220eca1b55eb1c59b1f31efd91f66a450af2) - **refactor:** use generalized utility _(by Athan Reines)_
-   [`7f54590`](https://github.com/stdlib-js/stdlib/commit/7f54590d0556e5c8b13d8bc2c527dbfc90e55201) - **refactor:** use generalized utility _(by Athan Reines)_
-   [`45ee3d6`](https://github.com/stdlib-js/stdlib/commit/45ee3d69be75dcd538d8fde2f2b23ac100995c4b) - **refactor:** use generalized utility _(by Athan Reines)_
-   [`51e9e67`](https://github.com/stdlib-js/stdlib/commit/51e9e67bf770b750204cb4f97b0420faa06191ce) - **refactor:** use generalized utility _(by Athan Reines)_
-   [`6ebb5c9`](https://github.com/stdlib-js/stdlib/commit/6ebb5c96300bde3f75f7cbae57fdecf8c5a08f93) - **refactor:** use generalized utility _(by Athan Reines)_
-   [`24cd22d`](https://github.com/stdlib-js/stdlib/commit/24cd22d47029be52bb7992bcdb839edb7711b68f) - **refactor:** call into generalized utility _(by Athan Reines)_
-   [`622fb73`](https://github.com/stdlib-js/stdlib/commit/622fb73db38259c72bcbf0d10afa063400914f24) - **test:** fix condition _(by Athan Reines)_
-   [`1e5789c`](https://github.com/stdlib-js/stdlib/commit/1e5789c70b7400b0ff1cd71d06798c1e5b26f16b) - **feat:** add `blockSize` to namespace _(by Athan Reines)_
-   [`a6117b1`](https://github.com/stdlib-js/stdlib/commit/a6117b1bd697083439d740567d41cbfa754f68ab) - **feat:** add `quinaryBlockSize` to namespace _(by Athan Reines)_
-   [`c6dca39`](https://github.com/stdlib-js/stdlib/commit/c6dca39c634f8c016dc6fa4d0330a47bba977eaf) - **feat:** add `quaternaryBlockSize` to namespace _(by Athan Reines)_
-   [`2d51ff6`](https://github.com/stdlib-js/stdlib/commit/2d51ff6a1af79d361401ff928fb755bfaa1170f7) - **feat:** add `ndarray/base/tiling-block-size` _(by Athan Reines)_
-   [`9c75b30`](https://github.com/stdlib-js/stdlib/commit/9c75b302a82df9b6c580b9f8afc647773e5684a3) - **feat:** add `ndarray/base/quinary-tiling-block-size` [(#9871)](https://github.com/stdlib-js/stdlib/pull/9871) _(by Muhammad Haris, Athan Reines)_
-   [`d84de96`](https://github.com/stdlib-js/stdlib/commit/d84de9698683c20fa3b67eb9d2a615a403f6b707) - **feat:** add `ndarray/base/quaternary-tiling-block-size` [(#9838)](https://github.com/stdlib-js/stdlib/pull/9838) _(by Muhammad Haris, Athan Reines)_
-   [`8f8998f`](https://github.com/stdlib-js/stdlib/commit/8f8998f02831c2db69698a26769916d68acfe54f) - **feat:** update `ndarray/base` TypeScript declarations [(#9913)](https://github.com/stdlib-js/stdlib/pull/9913) _(by stdlib-bot)_
-   [`196734e`](https://github.com/stdlib-js/stdlib/commit/196734eccb0d43439332b2a275fb3a50cb73df67) - **docs:** update namespace table of contents [(#9915)](https://github.com/stdlib-js/stdlib/pull/9915) _(by stdlib-bot)_
-   [`b6d8bcc`](https://github.com/stdlib-js/stdlib/commit/b6d8bcc8e3a285d4f874748191904580321aa0e8) - **feat:** add `quinaryLoopOrder` to namespace _(by Athan Reines)_
-   [`f3a6bc0`](https://github.com/stdlib-js/stdlib/commit/f3a6bc070f6ac5e2dee1374534ba6b0c134e4db6) - **feat:** add `quaternaryLoopOrder` to namespace _(by Athan Reines)_
-   [`02b9b76`](https://github.com/stdlib-js/stdlib/commit/02b9b7662449c9a04917e1353a8b53ff85df45d4) - **feat:** add `broadcastScalarLike` to namespace _(by Athan Reines)_
-   [`483630f`](https://github.com/stdlib-js/stdlib/commit/483630fecc6f60fb8fbbe4066d37a95e3dd1e48e) - **feat:** add `ndarray/base/broadcast-scalar-like` [(#9893)](https://github.com/stdlib-js/stdlib/pull/9893) _(by Muhammad Haris, Athan Reines)_
-   [`65aa64a`](https://github.com/stdlib-js/stdlib/commit/65aa64a2f860129b3ca2f09f47641e4355303799) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`dad3808`](https://github.com/stdlib-js/stdlib/commit/dad3808a07099bb09b7eaa4c03260aefee2e1ace) - **bench:** create empty ndarrays for better dtype generality _(by Athan Reines)_
-   [`11cc2cf`](https://github.com/stdlib-js/stdlib/commit/11cc2cf8869a4b6ebf48545d5678eda25513529e) - **fix:** use ndarray assertion utility _(by Athan Reines)_
-   [`ebe7a8b`](https://github.com/stdlib-js/stdlib/commit/ebe7a8b476f13186ac83014965e4b60e502e6135) - **feat:** add `ndarray/base/quaternary-loop-interchange-order` [(#9832)](https://github.com/stdlib-js/stdlib/pull/9832) _(by Muhammad Haris)_
-   [`4641a30`](https://github.com/stdlib-js/stdlib/commit/4641a30d086f904746679c39e05898ecc65a3778) - **feat:** add `ndarray/base/quinary-loop-interchange-order` [(#9870)](https://github.com/stdlib-js/stdlib/pull/9870) _(by Muhammad Haris)_
-   [`4a2e646`](https://github.com/stdlib-js/stdlib/commit/4a2e6469a8bcab9e12a0a758c12aae7dbbf4da46) - **chore:** fix JavaScript lint errors [(#9846)](https://github.com/stdlib-js/stdlib/pull/9846) _(by Suyash Pathak, Athan Reines)_
-   [`f9db7b8`](https://github.com/stdlib-js/stdlib/commit/f9db7b8a5287fffa18da2ba9438513bb05cfb194) - **docs:** update namespace table of contents [(#9884)](https://github.com/stdlib-js/stdlib/pull/9884) _(by stdlib-bot)_
-   [`45ca891`](https://github.com/stdlib-js/stdlib/commit/45ca891a86f94011ad8b407ba8cf53a7cecbb7b5) - **refactor:** rename `with` alias to `ndarrayWith` in `ndarray` _(by Philipp Burckhardt)_
-   [`68446dc`](https://github.com/stdlib-js/stdlib/commit/68446dcb55d7b08e39baf6efae7ba5ba038c923f) - **docs:** update namespace table of contents [(#9848)](https://github.com/stdlib-js/stdlib/pull/9848) _(by stdlib-bot)_
-   [`be2d13e`](https://github.com/stdlib-js/stdlib/commit/be2d13ea3b0b13e51fbc9a51a0788b03d1eb3618) - **chore:** fix JavaScript lint errors [(#9796)](https://github.com/stdlib-js/stdlib/pull/9796) _(by 가은 정)_
-   [`eee0e09`](https://github.com/stdlib-js/stdlib/commit/eee0e097b23ead16e0933da53a9a1c40dc5b713e) - **docs:** remove extra empty line [(#9756)](https://github.com/stdlib-js/stdlib/pull/9756) _(by stdlib-bot)_
-   [`c9e2fc3`](https://github.com/stdlib-js/stdlib/commit/c9e2fc31d0016bd526c33ca8b3eefb7a6999fb2e) - **docs:** update `ndarray` TypeScript declarations [(#9757)](https://github.com/stdlib-js/stdlib/pull/9757) _(by stdlib-bot)_
-   [`01c8ec0`](https://github.com/stdlib-js/stdlib/commit/01c8ec0123460ecfe8cd001e9f3cc2a67ff5b971) - **chore:** fix JavaScript lint errors [(#8565)](https://github.com/stdlib-js/stdlib/pull/8565) _(by kaushal-kumar-it)_
-   [`e2c03c0`](https://github.com/stdlib-js/stdlib/commit/e2c03c048787bde4a01ed8b6968ea6437e9e652a) - **docs:** improve doctests for complex number instances in `ndarray/base/unary` [(#8999)](https://github.com/stdlib-js/stdlib/pull/8999) _(by Aryan kumar, Athan Reines)_
-   [`51f5eea`](https://github.com/stdlib-js/stdlib/commit/51f5eea4350c3aff97620bda4ff3066935c23e3f) - **docs:** improve doctests for ndarray instances in `ndarray/some-by` [(#9410)](https://github.com/stdlib-js/stdlib/pull/9410) _(by kaushal-kumar-it, Athan Reines)_
-   [`571b88f`](https://github.com/stdlib-js/stdlib/commit/571b88f7e7b93c3578efc017cb8e3bd9b6b99954) - **docs:** improve doctests for ndarray instances in `ndarray/map` [(#9676)](https://github.com/stdlib-js/stdlib/pull/9676) _(by Shreelaxmi Hegde, Athan Reines)_
-   [`709563c`](https://github.com/stdlib-js/stdlib/commit/709563c0d7337b5c0632d1988fb263cf39305f86) - **feat:** update `ndarray/base` TypeScript declarations [(#9716)](https://github.com/stdlib-js/stdlib/pull/9716) _(by stdlib-bot)_
-   [`6aee8e2`](https://github.com/stdlib-js/stdlib/commit/6aee8e232a2cebd57d5246d76ffe08e67941c0a4) - **docs:** move content to notes _(by Athan Reines)_
-   [`93e0c79`](https://github.com/stdlib-js/stdlib/commit/93e0c79faa246da751b6d7a640b5133fefad00f2) - **refactor:** return the input ndarray and update examples _(by Athan Reines)_
-   [`d5ddfc7`](https://github.com/stdlib-js/stdlib/commit/d5ddfc76b9363a57791e018c8435c33dd18a9bee) - **style:** remove empty line _(by Athan Reines)_
-   [`afa33d2`](https://github.com/stdlib-js/stdlib/commit/afa33d21dadcaf449b9950ea9ec30a12f4596738) - **docs:** update examples [(#9700)](https://github.com/stdlib-js/stdlib/pull/9700) _(by stdlib-bot)_
-   [`fdfdf13`](https://github.com/stdlib-js/stdlib/commit/fdfdf139a4f787dd67d5cdcf94130bf6469c92a2) - **docs:** fix example to ensure valid type promotion _(by Athan Reines)_
-   [`f738a37`](https://github.com/stdlib-js/stdlib/commit/f738a37c1cc32a740c7ecc4cbc7982eca26f67d2) - **feat:** add `ternaryBlockSize` to namespace _(by Athan Reines)_
-   [`b490370`](https://github.com/stdlib-js/stdlib/commit/b49037059ac498f7e864cb83f0cf59b3feb3b459) - **feat:** add `ternaryLoopOrder` to namespace _(by Athan Reines)_
-   [`88e4096`](https://github.com/stdlib-js/stdlib/commit/88e4096e8e5941fecc15ef2fd2d5b27e91d69233) - **feat:** add `ternary` to namespace _(by Athan Reines)_
-   [`5fbedba`](https://github.com/stdlib-js/stdlib/commit/5fbedba2f71e2c6a20c33f0de574d0060536c0f5) - **feat:** add `ternaryOutputDataType` to namespace _(by Athan Reines)_
-   [`9d38a93`](https://github.com/stdlib-js/stdlib/commit/9d38a9324e99a3a00f733b30a37510e8d1e4b6a4) - **feat:** add `ndarray/base/ternary-output-dtype` _(by Athan Reines)_
-   [`6d4630b`](https://github.com/stdlib-js/stdlib/commit/6d4630be9a3d2d65b464ca289db0c8db452466f2) - **docs:** update to support data type objects and be opaque regarding return value _(by Athan Reines)_
-   [`4f2cdaa`](https://github.com/stdlib-js/stdlib/commit/4f2cdaafcee4670fb5b1b5f562d445d7367c8404) - **docs:** update to support data type objects and be opaque regarding return value _(by Athan Reines)_
-   [`c6e2443`](https://github.com/stdlib-js/stdlib/commit/c6e24436d222d609c3ea153fd81f31e1d16451bc) - **feat:** add `ndarray/base/ternary` [(#9566)](https://github.com/stdlib-js/stdlib/pull/9566) _(by Muhammad Haris, Athan Reines)_
-   [`0e64df0`](https://github.com/stdlib-js/stdlib/commit/0e64df09f90ee261c1bf2dc56ae5ad3c1705b120) - **docs:** update examples [(#9688)](https://github.com/stdlib-js/stdlib/pull/9688) _(by stdlib-bot)_
-   [`f477420`](https://github.com/stdlib-js/stdlib/commit/f477420675c7c2b4c00729e0ed7ef75d4e1cdb11) - **test:** add tests to `ndarray/count-if` [(#9671)](https://github.com/stdlib-js/stdlib/pull/9671) _(by Muhammad Haris, Athan Reines)_
-   [`892be43`](https://github.com/stdlib-js/stdlib/commit/892be43dfec83129f37877bae20fff27f73f8cf2) - **test:** fix description _(by Athan Reines)_
-   [`2699f38`](https://github.com/stdlib-js/stdlib/commit/2699f38dd49d6686d3104a9100b2c05fe8d537f2) - **docs:** improve doctests for ndarray instances in `ndarray/filter-map` [(#9663)](https://github.com/stdlib-js/stdlib/pull/9663) _(by Shreelaxmi Hegde, Athan Reines)_
-   [`0376e06`](https://github.com/stdlib-js/stdlib/commit/0376e06fa1a8c4aebe3bfe8f708136f86432f9eb) - **docs:** improve doctests for ndarray instances in `ndarray/fliplr` [(#9672)](https://github.com/stdlib-js/stdlib/pull/9672) _(by Shreelaxmi Hegde)_
-   [`6a08125`](https://github.com/stdlib-js/stdlib/commit/6a0812589be9a47f48809b7223377399c24ba272) - **docs:** improve doctests for ndarray instances in `ndarray/flipud` [(#9673)](https://github.com/stdlib-js/stdlib/pull/9673) _(by Shreelaxmi Hegde)_
-   [`2f7e474`](https://github.com/stdlib-js/stdlib/commit/2f7e474c405543951d4104d10b1e186ead3a68ee) - **test:** add tests to `ndarray/count-falsy` [(#9670)](https://github.com/stdlib-js/stdlib/pull/9670) _(by Muhammad Haris)_
-   [`141399c`](https://github.com/stdlib-js/stdlib/commit/141399ca349aa5d998ba9d5df2e46f4ceb316210) - **docs:** improve doctests for ndarray instances in `ndarray/flatten-by` [(#9666)](https://github.com/stdlib-js/stdlib/pull/9666) _(by Shreelaxmi Hegde)_
-   [`bb5b731`](https://github.com/stdlib-js/stdlib/commit/bb5b7312bfd8a87b84615de701b8c1e132521e93) - **docs:** improve doctests for ndarray instances in `ndarray/flatten-from` [(#9668)](https://github.com/stdlib-js/stdlib/pull/9668) _(by Shreelaxmi Hegde)_
-   [`3686f6f`](https://github.com/stdlib-js/stdlib/commit/3686f6f542397f4000ce69cd3f1e9f5052d68321) - **docs:** improve doctests for ndarray instances in `ndarray/flatten` [(#9665)](https://github.com/stdlib-js/stdlib/pull/9665) _(by Shreelaxmi Hegde)_
-   [`279f181`](https://github.com/stdlib-js/stdlib/commit/279f1817651a774f8d97f053529ac2bd94a94f91) - **docs:** update parameter name and description in `ndarray/base` TypeScript declaration  [(#9660)](https://github.com/stdlib-js/stdlib/pull/9660) _(by stdlib-bot)_
-   [`7169fdd`](https://github.com/stdlib-js/stdlib/commit/7169fdd88c02203cb5eb31969417c99bff24057f) - **docs:** update `ndarray` TypeScript declaration example code [(#9661)](https://github.com/stdlib-js/stdlib/pull/9661) _(by stdlib-bot)_
-   [`426da6e`](https://github.com/stdlib-js/stdlib/commit/426da6ec175dfdb72a9435612069bd5e2819b194) - **test:** add tests to `ndarray/count-truthy` for complete test code coverage [(#9593)](https://github.com/stdlib-js/stdlib/pull/9593) _(by Muhammad Haris, Athan Reines)_
-   [`a5a3d29`](https://github.com/stdlib-js/stdlib/commit/a5a3d29ccbc51f322d2f8d84608411e3ebce3d11) - **docs:** improve doctests for ndarray instances in `ndarray/filter` [(#9606)](https://github.com/stdlib-js/stdlib/pull/9606) _(by Harshit Verma, Athan Reines)_
-   [`63e3c0c`](https://github.com/stdlib-js/stdlib/commit/63e3c0c70c31fae2111b4dfb4141a3665bc0dea0) - **test:** add tests to `ndarray/find` [(#9311)](https://github.com/stdlib-js/stdlib/pull/9311) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`582d828`](https://github.com/stdlib-js/stdlib/commit/582d8280f7d6f077f686db7348e3132971476939) - **test:** add tests _(by Athan Reines)_
-   [`59c9027`](https://github.com/stdlib-js/stdlib/commit/59c90279d6241a73c8d82fd92c49f64c4f068db7) - **test:** add tests _(by Athan Reines)_
-   [`8ea33d5`](https://github.com/stdlib-js/stdlib/commit/8ea33d58d9a5beb31e6023ceaf331fc4175c74fa) - **docs:** rename parameter _(by Athan Reines)_
-   [`5149a6b`](https://github.com/stdlib-js/stdlib/commit/5149a6b650b60568bd0df248c2a97a3d8ca2ca87) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`1aff763`](https://github.com/stdlib-js/stdlib/commit/1aff763c61863b7d737a699db89729d2bba0e1bc) - **feat:** add `ndarray/spread-dimensions` [(#9424)](https://github.com/stdlib-js/stdlib/pull/9424) _(by Muhammad Haris, Athan Reines)_
-   [`9d53583`](https://github.com/stdlib-js/stdlib/commit/9d53583c9f82e1b2e5dc084849d98bd9c3214d45) - **test:** update descriptions _(by Athan Reines)_
-   [`3c567b6`](https://github.com/stdlib-js/stdlib/commit/3c567b634cf5e5fa5e31b64f94206db5b4a88133) - **feat:** update `ndarray/base` TypeScript declarations (#9640) [(#9640)](https://github.com/stdlib-js/stdlib/pull/9640) _(by stdlib-bot)_
-   [`483acba`](https://github.com/stdlib-js/stdlib/commit/483acba3dbcea263aa0014a2db41e1c073f8338b) - **feat:** add `ndarray/find-last` [(#8724)](https://github.com/stdlib-js/stdlib/pull/8724) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`90021da`](https://github.com/stdlib-js/stdlib/commit/90021dae5b5a3b4fbeb5e2366c71b5ddf2095555) - **chore:** clean-up _(by Athan Reines)_
-   [`fd99657`](https://github.com/stdlib-js/stdlib/commit/fd99657f0da9706d3c1d7b03c5f9caf97069d3df) - **feat:** add `ndarray/prepend-singleton-dimensions` [(#9478)](https://github.com/stdlib-js/stdlib/pull/9478) _(by Muhammad Haris, Athan Reines)_
-   [`f475c84`](https://github.com/stdlib-js/stdlib/commit/f475c843a4b1579eef6533e464e4c16766d7ecdd) - **feat:** add writable parameter to `ndarray/base/expand-dimensions` [(#9476)](https://github.com/stdlib-js/stdlib/pull/9476) _(by Muhammad Haris, Athan Reines)_
-   [`da6ecc9`](https://github.com/stdlib-js/stdlib/commit/da6ecc96d7f503e03007eef616703fc7a71587b8) - **chore:** fix JavaScript lint errors [(#9572)](https://github.com/stdlib-js/stdlib/pull/9572) _(by Shreelaxmi Hegde, Athan Reines)_
-   [`ed3afe7`](https://github.com/stdlib-js/stdlib/commit/ed3afe7252708109f1a8350c15bcdabcc96f6e0a) - **chore:** fix C lint errors [(#9571)](https://github.com/stdlib-js/stdlib/pull/9571) _(by Geo Daoyu)_
-   [`46c47ec`](https://github.com/stdlib-js/stdlib/commit/46c47ec0c92f9a3608290ef8a6ca5cf0e9258866) - **refactor:** update paths _(by Neeraj Pathak)_
-   [`7b5a1b5`](https://github.com/stdlib-js/stdlib/commit/7b5a1b57e9d707ea3944a616d775620a8f188bd8) - **test:** add test case for sx _(by Philipp Burckhardt)_
-   [`df82f00`](https://github.com/stdlib-js/stdlib/commit/df82f006202c8ade82178b4f7839063706723894) - **docs:** fix require path _(by Philipp Burckhardt)_
-   [`016b07f`](https://github.com/stdlib-js/stdlib/commit/016b07f8610e21332af7bfbc38afbacdbeac8583) - **refactor:** rename/reorder parameters _(by Athan Reines)_
-   [`5f0a844`](https://github.com/stdlib-js/stdlib/commit/5f0a844380510aaa97c8ca7d1b539868132ae2e7) - **refactor:** rename/reorder parameters _(by Athan Reines)_
-   [`f40ccb7`](https://github.com/stdlib-js/stdlib/commit/f40ccb75929e92538b8c366145589addccdaafbe) - **feat:** add `ndarray/base/ternary-loop-interchange-order` [(#9499)](https://github.com/stdlib-js/stdlib/pull/9499) _(by Muhammad Haris, Athan Reines)_
-   [`1f79854`](https://github.com/stdlib-js/stdlib/commit/1f798549409c47de0261c5396dccf64012e54a9c) - **feat:** add `ndarray/base/ternary-tiling-block-size` [(#9495)](https://github.com/stdlib-js/stdlib/pull/9495) _(by Muhammad Haris, Athan Reines)_
-   [`327cda9`](https://github.com/stdlib-js/stdlib/commit/327cda9b2dda086b20da9ce256df388573486946) - **feat:** update `ndarray` TypeScript declarations [(#9508)](https://github.com/stdlib-js/stdlib/pull/9508) _(by stdlib-bot)_
-   [`873beeb`](https://github.com/stdlib-js/stdlib/commit/873beeb4042c9ada02dff4c40ec0de82887faa17) - **chore:** remove square bracket and add private annotation _(by Philipp Burckhardt)_
-   [`a7cbc8d`](https://github.com/stdlib-js/stdlib/commit/a7cbc8dbdbd69453891b1d5ffc1fcca9126910e2) - **feat:** move optional argument to options object in `ndarray/concat` [(#9480)](https://github.com/stdlib-js/stdlib/pull/9480) _(by Muhammad Haris, Athan Reines)_
-   [`9273054`](https://github.com/stdlib-js/stdlib/commit/9273054d9d5ab37c52da6ae37563b1289d7c8351) - **chore:** fix JavaScript lint errors [(#9473)](https://github.com/stdlib-js/stdlib/pull/9473) _(by Tejasvini Ramaswamy)_
-   [`15e8b35`](https://github.com/stdlib-js/stdlib/commit/15e8b358c586ae53ee8150469519149d1c42be2b) - **test:** address failing test _(by Athan Reines)_
-   [`34a837f`](https://github.com/stdlib-js/stdlib/commit/34a837fc5f24b1b2d91a63e655d52203112d605b) - **feat:** update `ndarray/base` TypeScript declarations [(#9447)](https://github.com/stdlib-js/stdlib/pull/9447) _(by stdlib-bot)_
-   [`7473138`](https://github.com/stdlib-js/stdlib/commit/7473138141acc4be120535f84160d49f836b86be) - **feat:** add writable parameter to `ndarray/base/prepend-singleton-dimensions` [(#9426)](https://github.com/stdlib-js/stdlib/pull/9426) _(by Muhammad Haris)_
-   [`7bc4a28`](https://github.com/stdlib-js/stdlib/commit/7bc4a28d0414765b9eeb23e52fb763fc99d7c658) - **docs:** update examples [(#9431)](https://github.com/stdlib-js/stdlib/pull/9431) _(by stdlib-bot)_
-   [`72be5b1`](https://github.com/stdlib-js/stdlib/commit/72be5b1a80bbbbb72c79f85e034e0cafc989f1c7) - **test:** use function accessors _(by Athan Reines)_
-   [`fdf2934`](https://github.com/stdlib-js/stdlib/commit/fdf2934a97d8c754e52045dd10127ee4d85b0dad) - **docs:** update dtype type and use accessor functions _(by Athan Reines)_
-   [`7475400`](https://github.com/stdlib-js/stdlib/commit/7475400f3b912be86c17f2a915d1a4febcc6522d) - **docs:** move content to notes _(by Athan Reines)_
-   [`e99cdea`](https://github.com/stdlib-js/stdlib/commit/e99cdea5e029b2f53b27482f7ee22821fb0b3b95) - **docs:** update dtype type _(by Athan Reines)_
-   [`e9a380f`](https://github.com/stdlib-js/stdlib/commit/e9a380f51a4457af9b155f18fe13d0aac95d51d8) - **docs:** update dtype type _(by Athan Reines)_
-   [`dcc971a`](https://github.com/stdlib-js/stdlib/commit/dcc971a838258413c22944447da8c6cd1c2a63f3) - **docs:** update examples and use accessor functions _(by Athan Reines)_
-   [`16ce439`](https://github.com/stdlib-js/stdlib/commit/16ce439eb07c2a3212008ed9d2f5f6848da200f1) - **refactor:** update examples and return the input ndarray _(by Athan Reines)_
-   [`508b9b9`](https://github.com/stdlib-js/stdlib/commit/508b9b99fc2547eb50be79ade7f68a34c5fd2146) - **docs:** update examples and use accessor functions _(by Athan Reines)_
-   [`11b2d44`](https://github.com/stdlib-js/stdlib/commit/11b2d445b8f91c8bf41e3c6cc9d53d6a3a9f0608) - **refactor:** ensure support for enumeration constants _(by Athan Reines)_
-   [`7c5881e`](https://github.com/stdlib-js/stdlib/commit/7c5881ea1b0a9251b4b758d24df128a4fab28fa6) - **docs:** update dtype type _(by Athan Reines)_
-   [`374beff`](https://github.com/stdlib-js/stdlib/commit/374beff1f47c81bea4dd825d3b25ce405c2f9375) - **docs:** update dtype type _(by Athan Reines)_
-   [`6c010ed`](https://github.com/stdlib-js/stdlib/commit/6c010ede1bf09077f25b1340c6874ac11bf16b08) - **test:** fix broken tests _(by Athan Reines)_
-   [`c380fdd`](https://github.com/stdlib-js/stdlib/commit/c380fdd083d276c4e7eea1c2e0b664abad95e7b9) - **refactor:** move functions to module scope _(by Athan Reines)_
-   [`0aeccc2`](https://github.com/stdlib-js/stdlib/commit/0aeccc26acf8805e65efec785132deec907dd073) - **refactor:** rename variable _(by Athan Reines)_
-   [`d0514f7`](https://github.com/stdlib-js/stdlib/commit/d0514f706cd96237b73f6b6cc02539534e5b0a00) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`cc057c6`](https://github.com/stdlib-js/stdlib/commit/cc057c682563ebf77e7c1b7c7a9168a57fb091e3) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`99a718f`](https://github.com/stdlib-js/stdlib/commit/99a718fb54e488b1afba8779182e011452096bec) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`359bba5`](https://github.com/stdlib-js/stdlib/commit/359bba54a7067cf75dd0e191f56cd1817ecc6e59) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`a412839`](https://github.com/stdlib-js/stdlib/commit/a4128395cf4695b457d72d1a665393cae6bd834d) - **refactor:** support dtype instances by normalizing dtypes to strings _(by Athan Reines)_
-   [`cadf4e1`](https://github.com/stdlib-js/stdlib/commit/cadf4e1b8d185dd7fe9c48d09651be8681d2f40b) - **docs:** update examples _(by Athan Reines)_
-   [`7ed84a3`](https://github.com/stdlib-js/stdlib/commit/7ed84a377820c9a20047b7329799467e58bd3171) - **docs:** fix examples _(by Athan Reines)_
-   [`6b360e5`](https://github.com/stdlib-js/stdlib/commit/6b360e548417af6331cee3ecad0f03f9203b9b16) - **refactor:** support dtype instances by normalizing provided dtypes to strings _(by Athan Reines)_
-   [`322b8cb`](https://github.com/stdlib-js/stdlib/commit/322b8cb870769d9198ddbcd0b89610b185ab57ff) - **build:** ensure dtypes are strings _(by Athan Reines)_
-   [`387beea`](https://github.com/stdlib-js/stdlib/commit/387beea5c84c7bd4f0aab41ec35e49819275c9b0) - **build:** ensure dtypes are strings _(by Athan Reines)_
-   [`2a887b7`](https://github.com/stdlib-js/stdlib/commit/2a887b7eb76a7f0ecc48133049868395b90ff196) - **refactor:** support data type instances _(by Athan Reines)_
-   [`760719b`](https://github.com/stdlib-js/stdlib/commit/760719b492247734f2778d4ace525d6719b2d202) - **refactor:** normalize a data type to a string _(by Athan Reines)_
-   [`a52bc78`](https://github.com/stdlib-js/stdlib/commit/a52bc786e790aa242a563cdaefb58107b6cd2d9b) - **refactor:** normalize a provided data type to a string _(by Athan Reines)_
-   [`982208c`](https://github.com/stdlib-js/stdlib/commit/982208cf3c840a5f3ff23378056cd7843dc1e173) - **docs:** update dtype type _(by Athan Reines)_
-   [`6c43167`](https://github.com/stdlib-js/stdlib/commit/6c4316733d615b06d301eec89c377838a6b56dd8) - **fix:** resolve normalized data type _(by Athan Reines)_
-   [`697b9ed`](https://github.com/stdlib-js/stdlib/commit/697b9edd6f85e39a03bed4f142814238bb3cdce8) - **docs:** update examples and docs to accommodate data type instances _(by Athan Reines)_
-   [`452cc00`](https://github.com/stdlib-js/stdlib/commit/452cc003a69938f9cdce6ed45219f41673af1c1f) - **docs:** update example _(by Athan Reines)_
-   [`5e87686`](https://github.com/stdlib-js/stdlib/commit/5e87686d428b0ae5570c1f0c56d4c6721b13643d) - **docs:** update examples to use ndarray instance notation _(by Athan Reines)_
-   [`67fe5f8`](https://github.com/stdlib-js/stdlib/commit/67fe5f8d3c4f7c7bbb322e648d48a462960b4b99) - **docs:** update type _(by Athan Reines)_
-   [`85d47b6`](https://github.com/stdlib-js/stdlib/commit/85d47b6504ee90577497e26357afa6e63c101df6) - **docs:** update types _(by Athan Reines)_
-   [`da7ea70`](https://github.com/stdlib-js/stdlib/commit/da7ea70b7b2de281c4c1364fe7dca3ef8ca7085c) - **refactor:** support data type instances _(by Athan Reines)_
-   [`b1623fe`](https://github.com/stdlib-js/stdlib/commit/b1623fe2c183124b2eb55736b4314329aea2856a) - **feat:** update `ndarray/base` TypeScript declarations [(#9420)](https://github.com/stdlib-js/stdlib/pull/9420) _(by stdlib-bot)_
-   [`50367fe`](https://github.com/stdlib-js/stdlib/commit/50367fe8a498ac1e3e80fe688eb5c3df2d57a82d) - **feat:** add `toFlippedud` to namespace _(by Athan Reines)_
-   [`e7d3d48`](https://github.com/stdlib-js/stdlib/commit/e7d3d486d1a9fc72f471b845d14f076d4f94ae60) - **feat:** add `toFlippedlr` to namespace _(by Athan Reines)_
-   [`1972ac5`](https://github.com/stdlib-js/stdlib/commit/1972ac52d4241dcd3523a859a5cfad4ba6184566) - **feat:** add `toReversedDimension` to namespace _(by Athan Reines)_
-   [`617c0f4`](https://github.com/stdlib-js/stdlib/commit/617c0f46c72c94a57fd571cddbcce1b06f342a57) - **feat:** add `dtypes2strings` to namespace _(by Athan Reines)_
-   [`a1169f1`](https://github.com/stdlib-js/stdlib/commit/a1169f183b26929e45d5a1293e1d27822e54b4be) - **feat:** add `ndarray/base/dtypes2strings` _(by Athan Reines)_
-   [`d66fe7c`](https://github.com/stdlib-js/stdlib/commit/d66fe7c95fa222a2a8b9c9c2930ed5e6ae7d476d) - **docs:** fix type _(by Athan Reines)_
-   [`19f99c8`](https://github.com/stdlib-js/stdlib/commit/19f99c8d5ca00057daef78dae609b13a82e04fa4) - **docs:** fix comment _(by Athan Reines)_
-   [`c1ac155`](https://github.com/stdlib-js/stdlib/commit/c1ac155e7e751a72a868ebae2f4667c338f834bd) - **fix:** update return type _(by Athan Reines)_
-   [`35c585c`](https://github.com/stdlib-js/stdlib/commit/35c585c9c40c66b881df40578a18331bafc3c48e) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`9333f71`](https://github.com/stdlib-js/stdlib/commit/9333f717337007d160cb66e57e7a97d4da2ff0c0) - **test:** add tests for DataType instances _(by Athan Reines)_
-   [`908b8bb`](https://github.com/stdlib-js/stdlib/commit/908b8bbc9abb690c1038d9a31eb99dc079584667) - **docs:** update `ndarray` TypeScript declarations [(#9405)](https://github.com/stdlib-js/stdlib/pull/9405) _(by stdlib-bot)_
-   [`880be90`](https://github.com/stdlib-js/stdlib/commit/880be90c78565355d6e6616def13ccf5037faeca) - **style:** add missing spaces before closing bracket _(by Philipp Burckhardt)_
-   [`3977119`](https://github.com/stdlib-js/stdlib/commit/39771197cd35f28f98740f9818a973b0e551e5af) - **test:** fix broken test _(by Athan Reines)_
-   [`6c8898d`](https://github.com/stdlib-js/stdlib/commit/6c8898d91f98aba98914c5a5963b4e3b0cc24811) - **test:** add tests for DataType instances _(by Athan Reines)_
-   [`c051895`](https://github.com/stdlib-js/stdlib/commit/c0518959311dbcad23153b1610239e6c1213daf7) - **test:** add tests for DataType instances _(by Athan Reines)_
-   [`627daa6`](https://github.com/stdlib-js/stdlib/commit/627daa60f853370c88a35b910e84501704a52675) - **test:** add test cases for DataType instances _(by Athan Reines)_
-   [`d3a0548`](https://github.com/stdlib-js/stdlib/commit/d3a05480e872e702db968bbe9f4d3610e8aed50d) - **test:** add tests for DataType instances _(by Athan Reines)_
-   [`d80dfe4`](https://github.com/stdlib-js/stdlib/commit/d80dfe41a1ef87da9fdf8c4cb88c3036134faa2f) - **docs:** improve doctests for ndarray instances in `ndarray/any-by` [(#9399)](https://github.com/stdlib-js/stdlib/pull/9399) _(by Rohit R Bhat, Athan Reines)_
-   [`45264d0`](https://github.com/stdlib-js/stdlib/commit/45264d0387509a18856c21c332349f16c8a81086) - **docs:** improve doctests for ndarray instances in `ndarray/some` [(#9388)](https://github.com/stdlib-js/stdlib/pull/9388) _(by kaushal-kumar-it, Athan Reines)_
-   [`626f31e`](https://github.com/stdlib-js/stdlib/commit/626f31e5f7aa40d0dc64f48fa3b9c4f87f9bf30c) - **feat:** update `ndarray/base` TypeScript declarations [(#9386)](https://github.com/stdlib-js/stdlib/pull/9386) _(by stdlib-bot)_
-   [`345c740`](https://github.com/stdlib-js/stdlib/commit/345c7404530f8c5ba7215bfe6e25cc5e4a0af640) - **docs:** improve doctests for ndarray instances in `ndarray/count-falsy` [(#9377)](https://github.com/stdlib-js/stdlib/pull/9377) _(by kaushal-kumar-it)_
-   [`daf2cc8`](https://github.com/stdlib-js/stdlib/commit/daf2cc847c77117f4c5ae4e5e99ae224bb592edc) - **refactor:** add writable parameter to `ndarray/base/spread-dimensions` [(#9370)](https://github.com/stdlib-js/stdlib/pull/9370) _(by Muhammad Haris, Athan Reines)_
-   [`48c3c32`](https://github.com/stdlib-js/stdlib/commit/48c3c32ed78e8cad7b2719f2b2a0328a66e1c9e3) - **feat:** add `ndarray/unshift` [(#9066)](https://github.com/stdlib-js/stdlib/pull/9066) _(by Muhammad Haris, Athan Reines)_
-   [`413ac14`](https://github.com/stdlib-js/stdlib/commit/413ac146c9b1f2552d44aec272a7d899122b6210) - **docs:** update examples [(#9358)](https://github.com/stdlib-js/stdlib/pull/9358) _(by stdlib-bot)_
-   [`9705997`](https://github.com/stdlib-js/stdlib/commit/970599728ed2c51b399d1a97aa567c47bfc7085e) - **docs:** improve doctests for ndarray instances in `ndarray/count-truthy` [(#9340)](https://github.com/stdlib-js/stdlib/pull/9340) _(by Lokesh Ranjan, Athan Reines)_
-   [`eaa7afb`](https://github.com/stdlib-js/stdlib/commit/eaa7afbbf6ea6499654b0f14ecbb7d59c0bf0d91) - **docs:** improve doctests for ndarray instances in `ndarray/any` [(#9345)](https://github.com/stdlib-js/stdlib/pull/9345) _(by DivitJain26)_
-   [`13dc3be`](https://github.com/stdlib-js/stdlib/commit/13dc3be658a96c61efecced1b0639f63081cf67d) - **docs:** improve doctests for ndarray instances in `ndarray/count-if` [(#9339)](https://github.com/stdlib-js/stdlib/pull/9339) _(by Lokesh Ranjan)_
-   [`32cb1a3`](https://github.com/stdlib-js/stdlib/commit/32cb1a34eaf2d337bbf7ec018df90c9b2ff80466) - **docs:** improve doctests for ndarray instances in `ndarray/concat1d` [(#9344)](https://github.com/stdlib-js/stdlib/pull/9344) _(by Lokesh Ranjan)_
-   [`fdd3aa1`](https://github.com/stdlib-js/stdlib/commit/fdd3aa1bd398edec9c30a05569b05a3aba1897ec) - **feat:** update `ndarray` TypeScript declarations [(#9335)](https://github.com/stdlib-js/stdlib/pull/9335) _(by stdlib-bot)_
-   [`46d9a44`](https://github.com/stdlib-js/stdlib/commit/46d9a441ddf70ca13ac2a8d61cf54c628876e537) - **docs:** improve doctests for ndarray instances in `ndarray/count-falsy` _(by Athan Reines)_
-   [`50ec01b`](https://github.com/stdlib-js/stdlib/commit/50ec01b7e6b99e92e033199246bae378a10ee479) - **style:** fix missing space _(by Athan Reines)_
-   [`a799baf`](https://github.com/stdlib-js/stdlib/commit/a799bafe59b868a07c99266ca494074a8037ce67) - **docs:** update examples _(by Athan Reines)_
-   [`b760fb5`](https://github.com/stdlib-js/stdlib/commit/b760fb5724fb36fb9ae5b18aaf642b3f25037cec) - **refactor:** rename `sentinelValue` option in `ndarray/find` _(by Muhammad Haris)_
-   [`178c4a3`](https://github.com/stdlib-js/stdlib/commit/178c4a33f559e1bdf0e6d3f2c4eb95b59ecd7210) - **docs:** update description _(by Athan Reines)_
-   [`59376ad`](https://github.com/stdlib-js/stdlib/commit/59376adf8a58a9cbf9a54dac8ee242e004b86631) - **refactor:** update error messages _(by Athan Reines)_
-   [`c709856`](https://github.com/stdlib-js/stdlib/commit/c709856b599f53f997353508b5cc1ae2b2bd1b2f) - **docs:** use parameter name from function signature _(by Philipp Burckhardt)_
-   [`a0191a5`](https://github.com/stdlib-js/stdlib/commit/a0191a5c95f5f40d8247e1e5679812aef0d81b1c) - **fix:** ensure sentinel value is passed through _(by Athan Reines)_
-   [`2e0f8e6`](https://github.com/stdlib-js/stdlib/commit/2e0f8e6476ccc5194c02d472a327fb8a425fdfae) - **feat:** add `ndarray/push` [(#9054)](https://github.com/stdlib-js/stdlib/pull/9054) _(by Muhammad Haris, Athan Reines)_
-   [`519b1d3`](https://github.com/stdlib-js/stdlib/commit/519b1d3f8c95f09c8f173083ed52ea0b051b7140) - **fix:** improve type specificity _(by Athan Reines)_
-   [`3feb022`](https://github.com/stdlib-js/stdlib/commit/3feb02271d5335920ebbd4ca0268f0a24340e168) - **feat:** add `ndarray/flatten-from-by` [(#9040)](https://github.com/stdlib-js/stdlib/pull/9040) _(by Muhammad Haris, Athan Reines)_
-   [`a21edb1`](https://github.com/stdlib-js/stdlib/commit/a21edb10488a1a40457575ca21f07257c1ef5369) - **chore:** fix C lint errors [(#9111)](https://github.com/stdlib-js/stdlib/pull/9111) _(by Geo Daoyu)_
-   [`d360fe5`](https://github.com/stdlib-js/stdlib/commit/d360fe525de98bfac66993c5c54b13fffccab822) - **feat:** add `ndarray/base/to-reversed-dimension` [(#8852)](https://github.com/stdlib-js/stdlib/pull/8852) _(by Muhammad Haris, Athan Reines)_
-   [`01ab290`](https://github.com/stdlib-js/stdlib/commit/01ab29036205f4a0507133c1a4a7fd429bb7bd9e) - **fix:** rename import in `ndarray/base/unary-strided1d-dispatch` to resolve conflict [(#9010)](https://github.com/stdlib-js/stdlib/pull/9010) _(by Muhammad Haris)_
-   [`53d181b`](https://github.com/stdlib-js/stdlib/commit/53d181b5581a10bee3ebe924a54f137544d309e4) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`f375981`](https://github.com/stdlib-js/stdlib/commit/f375981dd59f1ce6aa575e48bafa0e7998a7efdd) - **feat:** add `ndarray/base/to-flippedud` [(#8849)](https://github.com/stdlib-js/stdlib/pull/8849) _(by Muhammad Haris, Athan Reines)_
-   [`1080085`](https://github.com/stdlib-js/stdlib/commit/1080085cbf97a2d217339594fda596759a49386b) - **feat:** add `ndarray/base/to-flippedlr` [(#8848)](https://github.com/stdlib-js/stdlib/pull/8848) _(by Muhammad Haris, Athan Reines)_
-   [`2772189`](https://github.com/stdlib-js/stdlib/commit/2772189443aedf358ee73b3232feadd2a0acc581) - **docs:** improve doctests for complex number instances in `ndarray/base/broadcast-scalar` [(#8869)](https://github.com/stdlib-js/stdlib/pull/8869) _(by ashutoshsao, Athan Reines)_
-   [`ae93d82`](https://github.com/stdlib-js/stdlib/commit/ae93d8247174e8ba0a0bdcb20a14dfa6569b1542) - **docs:** add missing space _(by Philipp Burckhardt)_
-   [`c034ac5`](https://github.com/stdlib-js/stdlib/commit/c034ac5a8b15ac837619c50efa8db3266c897f8e) - **feat:** add `ndarray/concat1d` [(#8584)](https://github.com/stdlib-js/stdlib/pull/8584) _(by Muhammad Haris, Athan Reines)_
-   [`356e8a0`](https://github.com/stdlib-js/stdlib/commit/356e8a0f15db7f18f8be83272401dc90de4cc1a0) - **docs:** use boolean typed array in example _(by Philipp Burckhardt)_
-   [`493f0c2`](https://github.com/stdlib-js/stdlib/commit/493f0c2fe4ce47b5ea8e5fedd81ef68d028b83f9) - **feat:** update `ndarray` TypeScript declarations _(by Philipp Burckhardt)_
-   [`bf3b1ce`](https://github.com/stdlib-js/stdlib/commit/bf3b1ce6e981dc77af2a82a5936ac80b3d029e79) - **docs:** fix TSDoc return annotation _(by Philipp Burckhardt)_
-   [`53295ce`](https://github.com/stdlib-js/stdlib/commit/53295ce482ae3c95cc80afd5295acbc9f2a476eb) - **feat:** update `ndarray/base` TypeScript declarations _(by Philipp Burckhardt)_
-   [`13cebb5`](https://github.com/stdlib-js/stdlib/commit/13cebb5fa762fc7f6252cc9115d306dd43f5d564) - **chore:** fix Javascript lint errors [(#8797)](https://github.com/stdlib-js/stdlib/pull/8797) _(by Kate Suraev)_
-   [`ac2734e`](https://github.com/stdlib-js/stdlib/commit/ac2734ecf26371d363be61dbb4f3448c9cb964d4) - **docs:** address lint errors in TSDoc comments _(by Philipp Burckhardt)_
-   [`4d90d1a`](https://github.com/stdlib-js/stdlib/commit/4d90d1a8908b2328735f43fccaca8e9a1daffb35) - **docs:** fix example code in TSDoc declarations _(by Philipp Burckhardt)_
-   [`0eda9b1`](https://github.com/stdlib-js/stdlib/commit/0eda9b1af1d384b1a6be6fe1e80b36a32f69d55c) - **chore:** specify ESLint doctest alias _(by Philipp Burckhardt)_
-   [`2ffc422`](https://github.com/stdlib-js/stdlib/commit/2ffc422e0a5e583d45776ea7efc359186379bb0c) - **docs:** fix TSDoc return annotation values and example code _(by Philipp Burckhardt)_
-   [`e24d1a7`](https://github.com/stdlib-js/stdlib/commit/e24d1a701a3cb60714f3d44c0ff87341dd0d870a) - **feat:** update `ndarray/base/assert` TypeScript declarations _(by Philipp Burckhardt)_
-   [`41bc320`](https://github.com/stdlib-js/stdlib/commit/41bc320db9372557b8eb3341169981c96450b3bf) - **chore:** add alias for doctest lint rule _(by Philipp Burckhardt)_
-   [`5b98eea`](https://github.com/stdlib-js/stdlib/commit/5b98eeaa83f9762c4082b97ba7706fc682685b7c) - **docs:** regenerate TS declarations for `ndarray/vector` namespace _(by Philipp Burckhardt)_
-   [`dbfa538`](https://github.com/stdlib-js/stdlib/commit/dbfa538b304e97ac92eed25a73418f5f378b33e7) - **docs:** fix example code in TSDoc declaration comments _(by Philipp Burckhardt)_
-   [`4151b7e`](https://github.com/stdlib-js/stdlib/commit/4151b7ed79990e0f5d9ac7855627e905efe0ed40) - **chore:** fix C lint errors [(#8610)](https://github.com/stdlib-js/stdlib/pull/8610) _(by Geo Daoyu, Athan Reines)_
-   [`b1b2f82`](https://github.com/stdlib-js/stdlib/commit/b1b2f828fa547d05f7659b9bcb076aa0e32e28e5) - **feat:** add `ndarray/flipud` [(#8588)](https://github.com/stdlib-js/stdlib/pull/8588) _(by Muhammad Haris, Athan Reines)_
-   [`f1fbeb4`](https://github.com/stdlib-js/stdlib/commit/f1fbeb47d9a2a6672bc9690b0b006534168e904a) - **feat:** add `ndarray/fliplr` [(#8589)](https://github.com/stdlib-js/stdlib/pull/8589) _(by Muhammad Haris)_
-   [`c520b5a`](https://github.com/stdlib-js/stdlib/commit/c520b5a0cae0c85e946f8a646e7cc8c01b3b5673) - **docs:** address TSDoc lint errors and add doctest aliases _(by Philipp Burckhardt)_
-   [`3f7b1ed`](https://github.com/stdlib-js/stdlib/commit/3f7b1ed405cdb77a3357d424f462e8d3b2276df5) - **docs:** fix code in TSDoc examples _(by Philipp Burckhardt)_
-   [`7f55434`](https://github.com/stdlib-js/stdlib/commit/7f554349e50fc601e7ab4206ba1da0eceae93518) - **docs:** fix TSDoc comments example code and return annotation values _(by Philipp Burckhardt)_
-   [`47088cc`](https://github.com/stdlib-js/stdlib/commit/47088cc299d84289a904dd2e7d2cdf0aee9057aa) - **docs:** fix TSDoc comments example code and return annotation values _(by Philipp Burckhardt)_
-   [`f870646`](https://github.com/stdlib-js/stdlib/commit/f870646312fdbc9c2fb63bcfa7094cf889ed75f1) - **test:** add tests to `ndarray/base/count-truthy` [(#8301)](https://github.com/stdlib-js/stdlib/pull/8301) _(by Muhammad Haris, Athan Reines)_
-   [`555d6f3`](https://github.com/stdlib-js/stdlib/commit/555d6f3a7931b2c898fc8a6474ba81879f56d4d3) - **test:** add tests to `ndarray/base/count-falsy` [(#8305)](https://github.com/stdlib-js/stdlib/pull/8305) _(by Muhammad Haris, Athan Reines)_
-   [`ce0bfa5`](https://github.com/stdlib-js/stdlib/commit/ce0bfa50e43dc1f8ee15679b6194c1349730de59) - **test:** fix underlying buffer type _(by Athan Reines)_
-   [`2c288dd`](https://github.com/stdlib-js/stdlib/commit/2c288dd3ff3e8b2e9b3a0c9189a019ec962f24e8) - **test:** add tests to `ndarray/base/count-if` [(#8318)](https://github.com/stdlib-js/stdlib/pull/8318) _(by Muhammad Haris, Athan Reines)_
-   [`a2fd4d6`](https://github.com/stdlib-js/stdlib/commit/a2fd4d6929c7af4f33ebe97d53fec4b7a9bcbf33) - **feat:** add `ndarray/some` [(#8514)](https://github.com/stdlib-js/stdlib/pull/8514) _(by Muhammad Haris, Athan Reines)_
-   [`67f4feb`](https://github.com/stdlib-js/stdlib/commit/67f4feb3b59fc5466e8302977634d3d5113467a8) - **style:** remove space _(by Athan Reines)_
-   [`b7a1ba3`](https://github.com/stdlib-js/stdlib/commit/b7a1ba3a07bae5c3cf02aaa576fd2f24b0f62f2f) - **docs:** remove duplicated example _(by Philipp Burckhardt)_
-   [`298b612`](https://github.com/stdlib-js/stdlib/commit/298b612c3406864fddd120b84a713f657cafd458) - **chore:** fix JavaScript lint errors [(#8509)](https://github.com/stdlib-js/stdlib/pull/8509) _(by kaushal-kumar-it)_
-   [`a0a76ca`](https://github.com/stdlib-js/stdlib/commit/a0a76caf35c0df0a8de6406f56b32e59c89daf07) - **docs:** update namespace table of contents [(#8536)](https://github.com/stdlib-js/stdlib/pull/8536) _(by stdlib-bot)_
-   [`4b6f051`](https://github.com/stdlib-js/stdlib/commit/4b6f0510d4773574101122924f20cb4d987c2b38) - **feat:** add `complementShape` to namespace _(by Athan Reines)_
-   [`903f141`](https://github.com/stdlib-js/stdlib/commit/903f1415351afbabd33b859b0888ad2daa02ecc0) - **feat:** add `ndarray/base/complement-shape` _(by Athan Reines)_
-   [`37b26e6`](https://github.com/stdlib-js/stdlib/commit/37b26e6c62ada82439096f343c855bf1e80ef438) - **chore:** fix JavaScript lint errors [(#8519)](https://github.com/stdlib-js/stdlib/pull/8519) _(by kaushal-kumar-it, Athan Reines)_
-   [`c934b79`](https://github.com/stdlib-js/stdlib/commit/c934b79b7fef69aa707c58f8042648e3c7aa5925) - **docs:** update namespace table of contents [(#8517)](https://github.com/stdlib-js/stdlib/pull/8517) _(by stdlib-bot)_
-   [`037800a`](https://github.com/stdlib-js/stdlib/commit/037800a4294184df000d19e2ded62351016dce42) - **test:** use assertion utility and update example _(by Athan Reines)_
-   [`6d0ad29`](https://github.com/stdlib-js/stdlib/commit/6d0ad290fdb48864de0c09c5dd55c9eff7a22586) - **test:** use assertion utility and update example _(by Athan Reines)_
-   [`e091542`](https://github.com/stdlib-js/stdlib/commit/e091542b1f458f3dfb68bdae82314930575404c7) - **docs:** update example _(by Athan Reines)_
-   [`7378ba6`](https://github.com/stdlib-js/stdlib/commit/7378ba6e3b77e50e90d4ea34cfecc263fdf8e65c) - **test:** use assertion utility _(by Athan Reines)_
-   [`ba6c568`](https://github.com/stdlib-js/stdlib/commit/ba6c568030bf47a3b8c8b2297e5d87fc093ed93b) - **feat:** add `toReversed` to namespace _(by Athan Reines)_
-   [`853fe75`](https://github.com/stdlib-js/stdlib/commit/853fe75bce7b8374fd7545c493cc89391b20636f) - **feat:** add `shift` to namespace _(by Athan Reines)_
-   [`e7715c7`](https://github.com/stdlib-js/stdlib/commit/e7715c7f1f74f3734ba9b7d5d367ea02b415b66e) - **feat:** add `reverseDimension` to namespace _(by Athan Reines)_
-   [`d07a5e1`](https://github.com/stdlib-js/stdlib/commit/d07a5e192a71096281f503feafa37869eb3748d8) - **feat:** add `reverse` to namespace _(by Athan Reines)_
-   [`1fb2b08`](https://github.com/stdlib-js/stdlib/commit/1fb2b0825c39f1684e43d13c021250d18e39a0ac) - **feat:** add `pop` to namespace _(by Athan Reines)_
-   [`bcedc5c`](https://github.com/stdlib-js/stdlib/commit/bcedc5c77b7bf65e93889ed4eea5b4476a738c4a) - **feat:** add `flattenFrom` to namespace _(by Athan Reines)_
-   [`c556b67`](https://github.com/stdlib-js/stdlib/commit/c556b67ae35b5c82e6620c2b3d3c91a22ac041d2) - **feat:** add `find` to namespace _(by Athan Reines)_
-   [`4365728`](https://github.com/stdlib-js/stdlib/commit/436572826828fdd56092f08ea927f6d25ad3aa02) - **feat:** add `concat` to namespace _(by Athan Reines)_
-   [`8b5a852`](https://github.com/stdlib-js/stdlib/commit/8b5a852ce0854b3676ea6f6dc6ed03008b502883) - **feat:** add `anyBy` to namespace _(by Athan Reines)_
-   [`6509ab5`](https://github.com/stdlib-js/stdlib/commit/6509ab543ec9b712cccb2f1d2527b0257bda88c0) - **feat:** add `any` to namespace _(by Athan Reines)_
-   [`8e0d78b`](https://github.com/stdlib-js/stdlib/commit/8e0d78b71b20d19c573df9730e3891eaba82c1d3) - **feat:** add `copy` to namespace _(by Athan Reines)_
-   [`83a01e7`](https://github.com/stdlib-js/stdlib/commit/83a01e723e9037a2c402c1e60b54bc678ef27078) - **fix:** enforce mostly-safe casting _(by Athan Reines)_
-   [`e33ce98`](https://github.com/stdlib-js/stdlib/commit/e33ce98738a5fb62a81d17dbcd8b1b2606c6f208) - **fix:** enforce mostly-safe casting _(by Athan Reines)_
-   [`73b90f9`](https://github.com/stdlib-js/stdlib/commit/73b90f98e772d959db84ae6c7e680469e3641e45) - **docs:** update examples _(by Athan Reines)_
-   [`3041dd6`](https://github.com/stdlib-js/stdlib/commit/3041dd64033596c03a6ed59f1a3e638fd48d4540) - **test:** use accessor functions and update docs _(by Athan Reines)_
-   [`e23e0c4`](https://github.com/stdlib-js/stdlib/commit/e23e0c4afb1a711ddc091197ea4dac8888aca03f) - **feat:** add `ndarray/copy` [(#8490)](https://github.com/stdlib-js/stdlib/pull/8490) _(by Muhammad Haris, Athan Reines)_
-   [`9e78d0f`](https://github.com/stdlib-js/stdlib/commit/9e78d0f090816b652f837318212b91117f5cbd9a) - **docs:** fix typo _(by Philipp Burckhardt)_
-   [`12eb3ae`](https://github.com/stdlib-js/stdlib/commit/12eb3aee1baf1aa53cea76e8149c59d8c702b0b2) - **test:** add missing parentheses to descriptions _(by Philipp Burckhardt)_
-   [`ce97f8e`](https://github.com/stdlib-js/stdlib/commit/ce97f8e6b4c85870b9b983d930820c98de7b3c2b) - **chore:** fix C lint errors [(#8486)](https://github.com/stdlib-js/stdlib/pull/8486) _(by Geo Daoyu, Athan Reines)_
-   [`5f5bb2d`](https://github.com/stdlib-js/stdlib/commit/5f5bb2d4277a24000b57fb07bc28d821500cd7e8) - **docs:** update namespace table of contents [(#8425)](https://github.com/stdlib-js/stdlib/pull/8425) _(by stdlib-bot, Athan Reines)_
-   [`97fb507`](https://github.com/stdlib-js/stdlib/commit/97fb507addda8bf32be3a3f376d387e528672149) - **fix:** handle mostly safe casts and refactor loop generation _(by Athan Reines)_
-   [`cad6845`](https://github.com/stdlib-js/stdlib/commit/cad68452e8d2a52ebe1ebfd74117d98197a4a568) - **feat:** add `isComplexFloatingPointDataTypeChar` to namespace _(by Athan Reines)_
-   [`b8c50f8`](https://github.com/stdlib-js/stdlib/commit/b8c50f8cb3942eeb670d144cb4089ff30ed7370b) - **feat:** add `ndarray/base/assert/is-complex-floating-point-data-type-char` _(by Athan Reines)_
-   [`ef3f025`](https://github.com/stdlib-js/stdlib/commit/ef3f025dad7f2b8a5a451b9cc3ec822cc66c1c2a) - **fix:** address copy-paste mistake _(by Athan Reines)_
-   [`a07dba7`](https://github.com/stdlib-js/stdlib/commit/a07dba7671e5c34b32277a26e8f2aa014f0868b4) - **feat:** add `nullaryStrided1dDispatchFactory` to namespace _(by Athan Reines)_
-   [`c2512eb`](https://github.com/stdlib-js/stdlib/commit/c2512eb60c1fea33fa164753e784a9ab3bd57451) - **feat:** add `some` to namespace _(by Athan Reines)_
-   [`8a3e72b`](https://github.com/stdlib-js/stdlib/commit/8a3e72b3478beaf05ef0f18326c6403debc51827) - **feat:** add `shift` to namespace _(by Athan Reines)_
-   [`8932249`](https://github.com/stdlib-js/stdlib/commit/8932249481c46eedb61ffc6e822560824ce26060) - **feat:** add `pop` to namespace _(by Athan Reines)_
-   [`c2ec9e2`](https://github.com/stdlib-js/stdlib/commit/c2ec9e21057480aa045e006da6c78babbeb29eee) - **feat:** add `flattenShapeFrom` to namespace _(by Athan Reines)_
-   [`136a4f7`](https://github.com/stdlib-js/stdlib/commit/136a4f78781b449c5c333f79768f6452c3084163) - **feat:** add `dtypeAlignment` to namespace _(by Athan Reines)_
-   [`9125dc2`](https://github.com/stdlib-js/stdlib/commit/9125dc20850e80b80ef9afbd6431b932b2924cef) - **feat:** add `copy` to namespace _(by Athan Reines)_
-   [`2b62970`](https://github.com/stdlib-js/stdlib/commit/2b62970851dfbb69e2c2d94ecb098fa741bc6617) - **feat:** add `dtypeChars` to namespace _(by Athan Reines)_
-   [`d5cb7ec`](https://github.com/stdlib-js/stdlib/commit/d5cb7ec32e06766b70f0c057472977a01c6643f1) - **feat:** add `ndarray/base/dtype-chars` _(by Athan Reines)_
-   [`542bbf7`](https://github.com/stdlib-js/stdlib/commit/542bbf774737915ba7cd359d904e007239e397f6) - **refactor:** pass ndarray view to internal function _(by Athan Reines)_
-   [`1a6e701`](https://github.com/stdlib-js/stdlib/commit/1a6e701ed9749678827c69b83d4780bd96d78015) - **feat:** add `ndarray/concat` [(#7969)](https://github.com/stdlib-js/stdlib/pull/7969) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`36fb4b9`](https://github.com/stdlib-js/stdlib/commit/36fb4b93d268a41fc21accf0af15fc815b00813e) - **docs:** update Markdown stdlib package URLs [(#8347)](https://github.com/stdlib-js/stdlib/pull/8347) _(by stdlib-bot)_
-   [`e07ebc2`](https://github.com/stdlib-js/stdlib/commit/e07ebc2ed009ef1fcf98ad476c6077c3a02a782f) - **docs:** update examples _(by Athan Reines)_
-   [`dcafcbc`](https://github.com/stdlib-js/stdlib/commit/dcafcbc6ddad41e4cd12d46dad426fe80bf7eab3) - **feat:** add `ndarray/base/some` [(#7653)](https://github.com/stdlib-js/stdlib/pull/7653) _(by Muhammad Haris, Athan Reines)_
-   [`186033e`](https://github.com/stdlib-js/stdlib/commit/186033e3cccf7faffaad1c101404de68f688027e) - **fix:** address off-by-one bug _(by Athan Reines)_
-   [`95313b8`](https://github.com/stdlib-js/stdlib/commit/95313b80fc669b87cf31298db9e03ff25cfdd312) - **fix:** address off-by-one bug _(by Athan Reines)_
-   [`c52126b`](https://github.com/stdlib-js/stdlib/commit/c52126b350f55f8d0b6a2622e367acdad9920dd6) - **fix:** address off-by-one bug _(by Athan Reines)_
-   [`12d0130`](https://github.com/stdlib-js/stdlib/commit/12d013004ea30a7d6eaf515df4875eee42feee89) - **fix:** address off-by-one bug _(by Athan Reines)_
-   [`f8c51b3`](https://github.com/stdlib-js/stdlib/commit/f8c51b3a7653d158c23babe3b0986bb20b8b4029) - **feat:** add `ndarray/find` [(#4398)](https://github.com/stdlib-js/stdlib/pull/4398) _(by Gururaj Gurram, Athan Reines, stdlib-bot, Muhammad Haris)_
-   [`4667d97`](https://github.com/stdlib-js/stdlib/commit/4667d97da041e8685f8f8c25a5345fa289dbaf9c) - **docs:** update type _(by Athan Reines)_
-   [`4b8a736`](https://github.com/stdlib-js/stdlib/commit/4b8a736be3db63bd001c4b556bf69f60045a9df2) - **feat:** add `ndarray/base/copy` [(#8329)](https://github.com/stdlib-js/stdlib/pull/8329) _(by Muhammad Haris, Athan Reines)_
-   [`4b9391c`](https://github.com/stdlib-js/stdlib/commit/4b9391cd318c753562d9c670fe2946e012fb15cb) - **chore:** fix C lint errors [(#8309)](https://github.com/stdlib-js/stdlib/pull/8309) _(by Navyansh Kesarwani, Athan Reines)_
-   [`a0de0e6`](https://github.com/stdlib-js/stdlib/commit/a0de0e64cebbdca08b7625a8357902c08268e92e) - **chore:** fix JavaScript lint errors [(#8226)](https://github.com/stdlib-js/stdlib/pull/8226) _(by Bhupesh Kumar, Athan Reines)_
-   [`0ccda74`](https://github.com/stdlib-js/stdlib/commit/0ccda74155ae15d3258c06cef82cbd08f5f3a730) - **chore:** fix C lint errors [(#8199)](https://github.com/stdlib-js/stdlib/pull/8199) _(by Geo Daoyu, Athan Reines)_
-   [`72317f7`](https://github.com/stdlib-js/stdlib/commit/72317f741a54745b3025f656e124c272e8bdf344) - **docs:** update related packages sections [(#8203)](https://github.com/stdlib-js/stdlib/pull/8203) _(by stdlib-bot)_
-   [`88af477`](https://github.com/stdlib-js/stdlib/commit/88af477a176c4eac745a0324892324611de6d494) - **chore:** address Javascript lint errors [(#8193)](https://github.com/stdlib-js/stdlib/pull/8193) _(by Shubham, Athan Reines)_
-   [`9d84704`](https://github.com/stdlib-js/stdlib/commit/9d8470471bc66b3a98da174b72a3ab4f9302744f) - **feat:** add `ndarray/flatten-from` [(#8153)](https://github.com/stdlib-js/stdlib/pull/8153) _(by Muhammad Haris, Athan Reines)_
-   [`06be0fa`](https://github.com/stdlib-js/stdlib/commit/06be0fad3ca61038f88e603e39e33504be481ed8) - **refactor:** use base constructor and fix comments _(by Athan Reines)_
-   [`6c6b466`](https://github.com/stdlib-js/stdlib/commit/6c6b466ce5d2dff9110a56322009f3d7f1944f8b) - **refactor:** use base constructor _(by Athan Reines)_
-   [`9889c81`](https://github.com/stdlib-js/stdlib/commit/9889c81a20c4f0d6115dcf2f65a1bf9f1072cf26) - **refactor:** remove unnecessary variable _(by Athan Reines)_
-   [`0023e16`](https://github.com/stdlib-js/stdlib/commit/0023e164329d4c737ab86ea2654adec96a217f86) - **refactor:** update error message _(by Athan Reines)_
-   [`157f4f4`](https://github.com/stdlib-js/stdlib/commit/157f4f4cd7cc3ce680dbfb538b3d8cbcfe5852dd) - **docs:** update comments _(by Athan Reines)_
-   [`17b3ee2`](https://github.com/stdlib-js/stdlib/commit/17b3ee291d0ff12089dcf3ff881771b41325ff28) - **chore:** fix C lint errors [(#8181)](https://github.com/stdlib-js/stdlib/pull/8181) _(by Piyush Goel, Athan Reines)_
-   [`cb7cf8c`](https://github.com/stdlib-js/stdlib/commit/cb7cf8ce407731354c5b2861ffa659c8adbc3149) - **feat:** add `ndarray/reverse-dimension` [(#8186)](https://github.com/stdlib-js/stdlib/pull/8186) _(by Muhammad Haris, Athan Reines)_
-   [`bc45275`](https://github.com/stdlib-js/stdlib/commit/bc4527566e313868d308532a06d9257156361e32) - **refactor:** simplify declarations by using generic _(by Athan Reines)_
-   [`50438e4`](https://github.com/stdlib-js/stdlib/commit/50438e4da3cedc7d964e8b80e4e7c602b9a04f90) - **style:** disable lint rule _(by Athan Reines)_
-   [`92b9d26`](https://github.com/stdlib-js/stdlib/commit/92b9d26a38360ed2b4b7a8f1fe21b31efc9192c8) - **feat:** add `ndarray/to-reversed` [(#8149)](https://github.com/stdlib-js/stdlib/pull/8149) _(by Muhammad Haris, Athan Reines)_
-   [`53374b7`](https://github.com/stdlib-js/stdlib/commit/53374b70682123e2b0dab22b6f642a544bf31513) - **feat:** add `ndarray/reverse` [(#8148)](https://github.com/stdlib-js/stdlib/pull/8148) _(by Muhammad Haris, Athan Reines)_
-   [`5d2dca1`](https://github.com/stdlib-js/stdlib/commit/5d2dca1fb86de3ac7e2b15c56ff948a9969d5abb) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`29cde0f`](https://github.com/stdlib-js/stdlib/commit/29cde0f6f44f4a6a4a70ff59b4ca2d2aab0ab4aa) - **feat:** add `ndarray/shift` [(#8147)](https://github.com/stdlib-js/stdlib/pull/8147) _(by Muhammad Haris, Athan Reines)_
-   [`08a671a`](https://github.com/stdlib-js/stdlib/commit/08a671a9e339db0bfbd5953891c9a9c3e1f5beb2) - **docs:** add note _(by Athan Reines)_
-   [`e49d1a0`](https://github.com/stdlib-js/stdlib/commit/e49d1a00ad07054f006f0a9a3fd52dbce217ea84) - **docs:** add note _(by Athan Reines)_
-   [`4583470`](https://github.com/stdlib-js/stdlib/commit/45834700742e84b03646e769e94d498ee66c65b4) - **docs:** add note _(by Athan Reines)_
-   [`d55cb4b`](https://github.com/stdlib-js/stdlib/commit/d55cb4bbda9f3810f92a2535fdbb60a62c60e161) - **docs:** add missing decimals _(by Athan Reines)_
-   [`607adbe`](https://github.com/stdlib-js/stdlib/commit/607adbe9aba4c11a689408c62930ca3901db5f7d) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`29d3bbb`](https://github.com/stdlib-js/stdlib/commit/29d3bbb5241884d149b000c3a76d59227686728f) - **chore:** fix C lint errors [(#8157)](https://github.com/stdlib-js/stdlib/pull/8157) _(by Geo Daoyu, Athan Reines)_
-   [`6760298`](https://github.com/stdlib-js/stdlib/commit/6760298d2f7e38a975e2f27b24edb0d258c9c218) - **feat:** add `ndarray/pop` [(#8145)](https://github.com/stdlib-js/stdlib/pull/8145) _(by Muhammad Haris, Athan Reines)_
-   [`23d7b87`](https://github.com/stdlib-js/stdlib/commit/23d7b87841cfebba942d5c35728dcd28a8336159) - **docs:** update example _(by Athan Reines)_
-   [`bf71563`](https://github.com/stdlib-js/stdlib/commit/bf7156340c62ef965aaa6f08bf156d8b414f8e96) - **docs:** update example _(by Athan Reines)_
-   [`4520512`](https://github.com/stdlib-js/stdlib/commit/45205122924bc8f8c38b3552430ef0fabc6647ab) - **feat:** add `ndarray/base/flatten-shape-from` [(#8151)](https://github.com/stdlib-js/stdlib/pull/8151) _(by Muhammad Haris, Athan Reines)_
-   [`8d55a46`](https://github.com/stdlib-js/stdlib/commit/8d55a4641a5e936d764313ebc470aa2ae38cfd17) - **docs:** update type _(by Athan Reines)_
-   [`534fbd0`](https://github.com/stdlib-js/stdlib/commit/534fbd0fab785e6e2b439cdf5966f0cbef47f570) - **feat:** add `ndarray/base/shift` [(#8118)](https://github.com/stdlib-js/stdlib/pull/8118) _(by Muhammad Haris, Athan Reines)_
-   [`95e69dc`](https://github.com/stdlib-js/stdlib/commit/95e69dce83d0cfb84e270e9db302ae35178728bd) - **test:** add tests to `ndarray/some-by` for complete test coverage [(#8125)](https://github.com/stdlib-js/stdlib/pull/8125) _(by Muhammad Haris, Athan Reines)_
-   [`b7368a4`](https://github.com/stdlib-js/stdlib/commit/b7368a45d5b0cc0bbdf695291837eee3d726da0a) - **fix:** handle edge case when provided an empty ndarray _(by Athan Reines)_
-   [`2798013`](https://github.com/stdlib-js/stdlib/commit/2798013a8edf4eb58a762928e8625089eef0f4f5) - **docs:** update example _(by Athan Reines)_
-   [`4dba8a6`](https://github.com/stdlib-js/stdlib/commit/4dba8a659480c7c39382084ba3bb7fdace936609) - **chore:** fix JavaScript lint errors [(#8134)](https://github.com/stdlib-js/stdlib/pull/8134) _(by Payal Goswami, Athan Reines)_
-   [`fa53483`](https://github.com/stdlib-js/stdlib/commit/fa534835906f659a1b322a1c2e5c7e3328db43ce) - **docs:** update Markdown stdlib package URLs [(#8131)](https://github.com/stdlib-js/stdlib/pull/8131) _(by stdlib-bot)_
-   [`ba14b89`](https://github.com/stdlib-js/stdlib/commit/ba14b8911df283cc272c48d8d382df60f1a3e750) - **feat:** add `ndarray/any-by` [(#8110)](https://github.com/stdlib-js/stdlib/pull/8110) _(by Muhammad Haris, Athan Reines)_
-   [`2ebf45f`](https://github.com/stdlib-js/stdlib/commit/2ebf45f557a99301791e2d4dbf23609372711f9b) - **docs:** update comments _(by Athan Reines)_
-   [`f84c1a6`](https://github.com/stdlib-js/stdlib/commit/f84c1a6ecbaf68b7dfbeef4576111bc277885d1a) - **fix:** remove unused parameter _(by Athan Reines)_
-   [`2848c77`](https://github.com/stdlib-js/stdlib/commit/2848c77bb0cf8fd2fc78fe72095a1aad2e545a36) - **fix:** improve type specificity, remove unreachable path, and fix docs _(by Athan Reines)_
-   [`b5a916e`](https://github.com/stdlib-js/stdlib/commit/b5a916e413d8658977ab2383ec6fe411f90c557d) - **feat:** update `ndarray/base` TypeScript declarations [(#8127)](https://github.com/stdlib-js/stdlib/pull/8127) _(by stdlib-bot)_
-   [`5c3691e`](https://github.com/stdlib-js/stdlib/commit/5c3691efad0d8f75effc471424caa0473cb264ac) - **test:** add tests to `ndarray/every` for complete test coverage [(#8124)](https://github.com/stdlib-js/stdlib/pull/8124) _(by Muhammad Haris, Athan Reines)_
-   [`5b42c46`](https://github.com/stdlib-js/stdlib/commit/5b42c466e82c41e5ef0d52bac26a1d4fa03ac31a) - **test:** fix description _(by Athan Reines)_
-   [`bf13b2e`](https://github.com/stdlib-js/stdlib/commit/bf13b2e3801d56c8ec137e4160834c424af5f40f) - **test:** fix descriptions _(by Athan Reines)_
-   [`2f5f302`](https://github.com/stdlib-js/stdlib/commit/2f5f3024197771149f91359080983ae86191caba) - **test:** fix description _(by Athan Reines)_
-   [`7ac6058`](https://github.com/stdlib-js/stdlib/commit/7ac6058fdc8d3eede7ff5bb4e02fcba4b54e0211) - **docs:** add comment _(by Athan Reines)_
-   [`0af16c9`](https://github.com/stdlib-js/stdlib/commit/0af16c9618cb9bf7f5f3c521a8dbfc3e3f640b42) - **style:** resolve lint errors _(by Athan Reines)_
-   [`70e9b6c`](https://github.com/stdlib-js/stdlib/commit/70e9b6c1b5b3521412ed4a8fed9ab3de337ab661) - **feat:** add `ndarray/base/pop` [(#8108)](https://github.com/stdlib-js/stdlib/pull/8108) _(by Muhammad Haris, Athan Reines)_
-   [`bef69f1`](https://github.com/stdlib-js/stdlib/commit/bef69f1647b16c21cec08955ed3b26b41937ebd2) - **style:** resolve lint errors _(by Athan Reines)_
-   [`d3aa7cd`](https://github.com/stdlib-js/stdlib/commit/d3aa7cd53d20216c70ee74a8d4de32a80e97be71) - **feat:** add `ndarray/any` [(#8113)](https://github.com/stdlib-js/stdlib/pull/8113) _(by Muhammad Haris, Athan Reines)_
-   [`d13a0fc`](https://github.com/stdlib-js/stdlib/commit/d13a0fca7737b8aa0206943ff11a5ca4f0cb3527) - **refactor:** remove unreachable path _(by Athan Reines)_
-   [`ce50d3e`](https://github.com/stdlib-js/stdlib/commit/ce50d3ecca395ef29f3883a70d8fbf1b3e7f38c1) - **docs:** fix grammar _(by Athan Reines)_
-   [`a86f514`](https://github.com/stdlib-js/stdlib/commit/a86f514dee23ab0536fe9e697e48a0fb2a9c5a22) - **test:** tweak test description _(by Philipp Burckhardt)_
-   [`00f16f2`](https://github.com/stdlib-js/stdlib/commit/00f16f2e8c6f5b675e586e8f1434eae9441787ac) - **test:** fix test description _(by Philipp Burckhardt)_
-   [`e45fd64`](https://github.com/stdlib-js/stdlib/commit/e45fd643c455293c39224899a16bcb4f8ea9e3db) - **feat:** update `ndarray` TypeScript declarations _(by Philipp Burckhardt)_
-   [`3590e0f`](https://github.com/stdlib-js/stdlib/commit/3590e0f954650d8129ca31cd2cbf3c6c3cfc097f) - **feat:** update `ndarray/iter` TypeScript declarations _(by Philipp Burckhardt)_
-   [`4352654`](https://github.com/stdlib-js/stdlib/commit/43526545d5bc73d7f7620dc7cc85bb456e5f37f1) - **feat:** update `ndarray/base` TypeScript declarations _(by Philipp Burckhardt)_
-   [`e76eee3`](https://github.com/stdlib-js/stdlib/commit/e76eee36993ff476d8329e7b9a5131e29960ffc2) - **feat:** update `ndarray/base/assert` TypeScript declarations _(by Philipp Burckhardt)_
-   [`31cb339`](https://github.com/stdlib-js/stdlib/commit/31cb339eecada54f0bba379206c4d97ef6f367bb) - **refactor:** add instanceof check to increase perf _(by Athan Reines)_
-   [`d6074e2`](https://github.com/stdlib-js/stdlib/commit/d6074e22f1bc049ded9d4a37e1d3ecbe64ee3f7e) - **docs:** fix require path _(by Athan Reines)_
-   [`9a85422`](https://github.com/stdlib-js/stdlib/commit/9a85422a57096503cb099dbc2a1b893ec9dc32f5) - **docs:** fix require path _(by Athan Reines)_
-   [`3d09030`](https://github.com/stdlib-js/stdlib/commit/3d09030cc4f13ac5fa69ce4a0fe2546464cdbf0c) - **docs:** document exported data type instances _(by Athan Reines)_
-   [`6f68eff`](https://github.com/stdlib-js/stdlib/commit/6f68effedeecde36720abe994269424b692d2663) - **feat:** add `dtypeObjects` to namespace _(by Athan Reines)_
-   [`57e97ae`](https://github.com/stdlib-js/stdlib/commit/57e97ae489b90d630a5f6789154eca2c92740bf9) - **feat:** add `ndarray/base/dtype-objects` _(by Athan Reines)_
-   [`2cbcb64`](https://github.com/stdlib-js/stdlib/commit/2cbcb64f40cca8ac4b0328e48abcf247abe4717d) - **docs:** access enum values via data type objects _(by Athan Reines)_
-   [`49013b4`](https://github.com/stdlib-js/stdlib/commit/49013b4760a464c19a9c858479d8d8c1344caa58) - **docs:** access enum values via data type objects _(by Athan Reines)_
-   [`ddccd36`](https://github.com/stdlib-js/stdlib/commit/ddccd36b228566f4b5c3287ecfb855f68970cf58) - **refactor:** make internal properties read-only and add instance check _(by Athan Reines)_
-   [`bd31cd9`](https://github.com/stdlib-js/stdlib/commit/bd31cd9ab358b0f2cecd1c82d42cd394e75bad75) - **refactor:** use internal utility and expose DataType instances, rather than enums _(by Athan Reines)_
-   [`5b491c9`](https://github.com/stdlib-js/stdlib/commit/5b491c98f454c2413c23eaa901543bef9e3642f2) - **fix:** allow enums to be nonpositive integers _(by Athan Reines)_
-   [`61d37ac`](https://github.com/stdlib-js/stdlib/commit/61d37acb4507de68f39331a22657278ae8eb78c3) - **refactor:** update require paths _(by Athan Reines)_
-   [`944c779`](https://github.com/stdlib-js/stdlib/commit/944c779002753edbe3ba889b01b555ae7863385e) - **refactor:** update require paths _(by Athan Reines)_
-   [`978698b`](https://github.com/stdlib-js/stdlib/commit/978698b1e3e7ddb8eed1a6b2540ece7139d20cdd) - **refactor:** update require path _(by Athan Reines)_
-   [`476b018`](https://github.com/stdlib-js/stdlib/commit/476b0181203eb4c523ebfb1390ad8c39dd509b24) - **refactor:** update require path _(by Athan Reines)_
-   [`45e2822`](https://github.com/stdlib-js/stdlib/commit/45e2822d8f257cfeb3911a40961ba6e95d437ed3) - **feat:** add `dtypeEnums` to namespace _(by Athan Reines)_
-   [`a263d70`](https://github.com/stdlib-js/stdlib/commit/a263d7026590a59eb0aba0c80b27df80733a4489) - **feat:** add `ndarray/base/dtype-enums` _(by Athan Reines)_
-   [`bcc1af5`](https://github.com/stdlib-js/stdlib/commit/bcc1af5db7947fcef9a41c727843453d14a9ced1) - **refactor:** update require paths to use lower-level utility _(by Athan Reines)_
-   [`b141f04`](https://github.com/stdlib-js/stdlib/commit/b141f0413f4893571f82c746453d128174a26137) - **feat:** add `dtypeStrings` to namespace _(by Athan Reines)_
-   [`1c38368`](https://github.com/stdlib-js/stdlib/commit/1c383680d297a2b8b3dd12c0db0e40a6a796e1e4) - **feat:** add `ndarray/base/dtype-strings` _(by Athan Reines)_
-   [`832da9f`](https://github.com/stdlib-js/stdlib/commit/832da9fbeec39f4bb00ad8ca14d322a1bc399faa) - **test:** fix require path _(by Athan Reines)_
-   [`ffe223b`](https://github.com/stdlib-js/stdlib/commit/ffe223b04476eb50c17cc7b94943ede80296aaa5) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`599cf73`](https://github.com/stdlib-js/stdlib/commit/599cf7317ccf5c97d7d110e0d38f4f7db14ad0d2) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`41fca83`](https://github.com/stdlib-js/stdlib/commit/41fca8339a466eed84400b23652fd60bd9c36e54) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`5a092db`](https://github.com/stdlib-js/stdlib/commit/5a092db317c571fc39eedfdf5f91cad01bf648ca) - **feat:** add support for struct and DataType values _(by Athan Reines)_
-   [`8526ef8`](https://github.com/stdlib-js/stdlib/commit/8526ef82af7ab10a98d22bd59796840cc81c22a4) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`8ae1c5e`](https://github.com/stdlib-js/stdlib/commit/8ae1c5e4a80d231ef27df9100efe5337f0be7e11) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`4b6bce8`](https://github.com/stdlib-js/stdlib/commit/4b6bce89254cfbbe7a008167ce7b4eccceaaea7e) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`55e56f0`](https://github.com/stdlib-js/stdlib/commit/55e56f0b239268c250b9e64d46f5914d24229e1b) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`a74c0e2`](https://github.com/stdlib-js/stdlib/commit/a74c0e2e7efd0b76b251d895f43d5c197512ba2b) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`2d8848b`](https://github.com/stdlib-js/stdlib/commit/2d8848b0a7e94aca604317a6d1e83b110d82f143) - **docs:** add comment _(by Athan Reines)_
-   [`6dd3bf6`](https://github.com/stdlib-js/stdlib/commit/6dd3bf6252e3808803c6a5ea00925247b592bd01) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`96ea877`](https://github.com/stdlib-js/stdlib/commit/96ea8778698f2979de10ac6d62d91b0d6bd65cae) - **feat:** add support for struct and data type objects _(by Athan Reines)_
-   [`7b1d601`](https://github.com/stdlib-js/stdlib/commit/7b1d6010a2b93231101815666acb7620185b650a) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`25164a7`](https://github.com/stdlib-js/stdlib/commit/25164a7ae8ac5285255e2d8097f3e123d9db3a38) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`c6ce94c`](https://github.com/stdlib-js/stdlib/commit/c6ce94c5cf69a183cbe369a56411192d8d99abe1) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`360ed63`](https://github.com/stdlib-js/stdlib/commit/360ed63a0e83c2cc4261df2b6075e1cc2c8f5dec) - **feat:** add support for non-string data tpes _(by Athan Reines)_
-   [`b60d327`](https://github.com/stdlib-js/stdlib/commit/b60d327ae58661ce0eb20d503aca140c683f9406) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`8e7dc95`](https://github.com/stdlib-js/stdlib/commit/8e7dc9562192062ab1e016d45ba32b9c3592fe97) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`bdd0013`](https://github.com/stdlib-js/stdlib/commit/bdd0013af7bb684e818bedaf287389165858105b) - **docs:** update JSDoc _(by Athan Reines)_
-   [`374953a`](https://github.com/stdlib-js/stdlib/commit/374953a8333a7467c5c8df1e1fc8d6763c4f33aa) - **docs:** update JSDoc _(by Athan Reines)_
-   [`f2d7632`](https://github.com/stdlib-js/stdlib/commit/f2d76323bdd92003f5b1f8457d884f589ef76bd5) - **docs:** update JSDoc _(by Athan Reines)_
-   [`70dda4f`](https://github.com/stdlib-js/stdlib/commit/70dda4f47b6613531ee298231ea60630174f3dcc) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`06bd6e0`](https://github.com/stdlib-js/stdlib/commit/06bd6e03ba8aae02b35f9a4da6724d686cf34da4) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`be5553d`](https://github.com/stdlib-js/stdlib/commit/be5553d64471b61353e42499666ab50502ab136b) - **feat:** add support for non-string data types _(by Athan Reines)_
-   [`3cb98f3`](https://github.com/stdlib-js/stdlib/commit/3cb98f3aa714b97cb714d45688421e9ac416d31c) - **test:** add tests for full branch coverage _(by Athan Reines)_
-   [`71a48b0`](https://github.com/stdlib-js/stdlib/commit/71a48b0b0ad86ba66a8109852f3b305e8caa06a0) - **refactor:** guard against `null` and `undefined` input values _(by Athan Reines)_
-   [`3ab207e`](https://github.com/stdlib-js/stdlib/commit/3ab207e1606e1b763451994fcf50dfcfc8e7f135) - **test:** update require path _(by Athan Reines)_
-   [`9088669`](https://github.com/stdlib-js/stdlib/commit/9088669147241ff682f034b0a2c1382d53650936) - **test:** provide missing argument _(by Athan Reines)_
-   [`3304071`](https://github.com/stdlib-js/stdlib/commit/33040719d3718582bd866243ced74fb7f5b67a7c) - **test:** provide missing argument _(by Athan Reines)_
-   [`d705c4c`](https://github.com/stdlib-js/stdlib/commit/d705c4ce5bd726a4be870909e5c62b87927858c5) - **refactor:** guard against `null` and `undefined` _(by Athan Reines)_
-   [`27f1ef7`](https://github.com/stdlib-js/stdlib/commit/27f1ef7f2cc984271a6de66ad2dff042651e750a) - **test:** ensure full branch coverage _(by Athan Reines)_
-   [`1908bae`](https://github.com/stdlib-js/stdlib/commit/1908bae6fe4852798ed12f620b59af50f762f2e5) - **feat:** add support for `struct` and `DataType` dtype values _(by Athan Reines)_
-   [`a83bb3d`](https://github.com/stdlib-js/stdlib/commit/a83bb3d053dd235dff135913f0c582e5c4391b80) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`ae21126`](https://github.com/stdlib-js/stdlib/commit/ae2112615cd460c39161a41c32d18b7ab600c885) - **feat:** add support for struct arrays _(by Athan Reines)_
-   [`3c4e7f2`](https://github.com/stdlib-js/stdlib/commit/3c4e7f277c952afa9feb1dd4b4a1061c2ffda881) - **docs:** update examples _(by Athan Reines)_
-   [`f660e38`](https://github.com/stdlib-js/stdlib/commit/f660e38225095ed8c07324924ff37098d6f96851) - **feat:** add support for `struct` and `DataType` dtype values _(by Athan Reines)_
-   [`fa26ede`](https://github.com/stdlib-js/stdlib/commit/fa26ede9709b9243a4c8032f0fdc8f37b8bf6053) - **feat:** add support for struct arrays _(by Athan Reines)_
-   [`04c434a`](https://github.com/stdlib-js/stdlib/commit/04c434ac661b2f006a1ab737efb1dec2a72b0efd) - **docs:** update type _(by Athan Reines)_
-   [`8d28862`](https://github.com/stdlib-js/stdlib/commit/8d28862f79b21b726cd80d47f85c73cf6d2d2d5c) - **feat:** add support for `struct` and `DataType` dtype values _(by Athan Reines)_
-   [`ecde0da`](https://github.com/stdlib-js/stdlib/commit/ecde0dab6fa80df5a13632b83ef780ba46861dd8) - **chore:** fix return annotation comments and spacing _(by Philipp Burckhardt)_
-   [`af83db7`](https://github.com/stdlib-js/stdlib/commit/af83db75a1e8d88d239111fe08f323d6bcc4f016) - **feat:** add support for `DataType` instances having a `Struct` value _(by Athan Reines)_
-   [`29bbe63`](https://github.com/stdlib-js/stdlib/commit/29bbe6352ed375283da50d7363cc537b72736765) - **refactor:** allow non-string dtypes and delegate to `ndarray/base/assign` for copying ndarray views _(by Athan Reines)_
-   [`fc43bac`](https://github.com/stdlib-js/stdlib/commit/fc43bac47c9c2419da27a568dce6d05e05dc904a) - **feat:** add `isEqualDataType` to namespace _(by Athan Reines)_
-   [`aa727fa`](https://github.com/stdlib-js/stdlib/commit/aa727fa586eed12d282eb46e49cdbd8e28e18712) - **feat:** add `ndarray/base/assert/is-equal-data-type` _(by Athan Reines)_
-   [`a278663`](https://github.com/stdlib-js/stdlib/commit/a2786634547c68e950444c8a16d522d2ab79e335) - **fix:** ensure \"generic\" data type objects are considered valid _(by Athan Reines)_
-   [`34a957c`](https://github.com/stdlib-js/stdlib/commit/34a957cac3f76bac1f00c5366802096b05c30e65) - **feat:** add support for `DataType` instances _(by Athan Reines)_
-   [`f89403b`](https://github.com/stdlib-js/stdlib/commit/f89403b0b93f16037e7a5c6aa7752efe9f7dd854) - **feat:** add `isDataTypeObject` to namespace _(by Athan Reines)_
-   [`c31794b`](https://github.com/stdlib-js/stdlib/commit/c31794b5f6f6c60db2c2f0f11ed274039db837a2) - **feat:** add `ndarray/base/assert/is-data-type-object` _(by Athan Reines)_
-   [`a814ceb`](https://github.com/stdlib-js/stdlib/commit/a814cebcda3422f9d2eebf58b57c955157c8422c) - **feat:** add custom `valueOf` method _(by Athan Reines)_
-   [`e700afd`](https://github.com/stdlib-js/stdlib/commit/e700afd0526ff2cc8f78cdb8743c749eceb09dd6) - **docs:** update type _(by Athan Reines)_
-   [`4a1b036`](https://github.com/stdlib-js/stdlib/commit/4a1b0361b7491efedfd3983f4a686601ba12c673) - **docs:** update type _(by Athan Reines)_
-   [`1285c82`](https://github.com/stdlib-js/stdlib/commit/1285c82a9767afae6ddf57df797eeff5ed1e49f3) - **docs:** update examples _(by Athan Reines)_
-   [`44e8ba9`](https://github.com/stdlib-js/stdlib/commit/44e8ba9168ad3babb155b78e5e8a091759567c66) - **docs:** update type _(by Athan Reines)_
-   [`3acf6f6`](https://github.com/stdlib-js/stdlib/commit/3acf6f69dd646f330a80cb299737133c06ca0dc8) - **test:** use functional APIs for accessing ndarray properties _(by Athan Reines)_
-   [`dcfa4df`](https://github.com/stdlib-js/stdlib/commit/dcfa4df5171c24115771b773205ddf2fa06d669f) - **docs:** update type _(by Athan Reines)_
-   [`33dc96a`](https://github.com/stdlib-js/stdlib/commit/33dc96a398f87940f6c69fb2c70409bc5715398d) - **docs:** update type _(by Athan Reines)_
-   [`0e246db`](https://github.com/stdlib-js/stdlib/commit/0e246db52925591bd3b2ea56ac34ec5e40da65e3) - **refactor:** resolve dtype string and update documented type _(by Athan Reines)_
-   [`88745e0`](https://github.com/stdlib-js/stdlib/commit/88745e0ec1040dcb70585877c2e64aafd9dfe79d) - **docs:** update type _(by Athan Reines)_
-   [`e9d58ab`](https://github.com/stdlib-js/stdlib/commit/e9d58abd0288a87700361673ba08d816a11d68fa) - **refactor:** resolve dtype string and update documented type _(by Athan Reines)_
-   [`2c42c06`](https://github.com/stdlib-js/stdlib/commit/2c42c06899b8274a4cbb93928affe62062309308) - **docs:** update type _(by Athan Reines)_
-   [`d83cf12`](https://github.com/stdlib-js/stdlib/commit/d83cf12d9e3a532a3378264da0ba530c0b2d95dd) - **docs:** update type _(by Athan Reines)_
-   [`ab2e77b`](https://github.com/stdlib-js/stdlib/commit/ab2e77bb82f0c6e7854e3279429a1ec8c6ff5603) - **docs:** update type _(by Athan Reines)_
-   [`8d35ca2`](https://github.com/stdlib-js/stdlib/commit/8d35ca2db2f6380c2fb549e6646e2274b44dcdef) - **test:** remove assertion to resolve CI failure _(by Athan Reines)_
-   [`0c9653f`](https://github.com/stdlib-js/stdlib/commit/0c9653fd653c0590e7250a9012fa498fbcc69f77) - **docs:** fix example output _(by Athan Reines)_
-   [`ba1c0f2`](https://github.com/stdlib-js/stdlib/commit/ba1c0f278e120cd42272fa2449bd13f045a469aa) - **feat:** add `fillSlice` to namespace _(by Athan Reines)_
-   [`f015917`](https://github.com/stdlib-js/stdlib/commit/f0159173d4db9e22bb1bd7c8b56c424b4d3e076e) - **feat:** add `flattenBy` to namespace _(by Athan Reines)_
-   [`8f440d7`](https://github.com/stdlib-js/stdlib/commit/8f440d7aeadc895a5a7a348e935389619d408a0e) - **feat:** add `flatten` to namespace _(by Athan Reines)_
-   [`f8e5205`](https://github.com/stdlib-js/stdlib/commit/f8e520591bc2a8d8436ebb4fbe1604a7376105cd) - **fix:** use correct `sliceAssign` alias _(by Athan Reines)_
-   [`c72e7c8`](https://github.com/stdlib-js/stdlib/commit/c72e7c87b41b3b9102a562928a43165e00b16f7b) - **feat:** add `DataType` to namespace _(by Athan Reines)_
-   [`8d411b1`](https://github.com/stdlib-js/stdlib/commit/8d411b127d3f42432f0fb1e91c7cccb7a61e848c) - **feat:** add `ndarray/dtype-ctor` _(by Athan Reines)_
-   [`08c21f1`](https://github.com/stdlib-js/stdlib/commit/08c21f19a3dc1c7352e4760c19c1ec8aab714b54) - **fix:** update return type _(by Athan Reines)_
-   [`97d7e56`](https://github.com/stdlib-js/stdlib/commit/97d7e567e463ab9942c9d1188bc0c5786827e09b) - **fix:** update return type _(by Athan Reines)_
-   [`6f6da0a`](https://github.com/stdlib-js/stdlib/commit/6f6da0afaa12ef31691ae659f6a005f140d81cd1) - **fix:** add missing argument to format strings _(by Philipp Burckhardt)_
-   [`f709450`](https://github.com/stdlib-js/stdlib/commit/f70945029cc35797e0af5ec1de2fda369b5c222a) - **docs:** correct grammar in JSDoc comments _(by Philipp Burckhardt)_
-   [`44c2368`](https://github.com/stdlib-js/stdlib/commit/44c23684fef779a6e62dc18dd01192b192785a41) - **feat:** add `ndarray/base/dtype-alignment` _(by Athan Reines)_
-   [`e5bf4a1`](https://github.com/stdlib-js/stdlib/commit/e5bf4a1e92052b705774cbb08bc74295cea3c5fc) - **docs:** update example _(by Athan Reines)_
-   [`8b85764`](https://github.com/stdlib-js/stdlib/commit/8b8576416a1925647193338763722d58d8c8752e) - **chore:** clean-up _(by Athan Reines)_
-   [`2b5e5c6`](https://github.com/stdlib-js/stdlib/commit/2b5e5c6be9fe4b9f1a0e235a6b50c4fe5554707b) - **fix:** account for edge case where `n <= 0` _(by Athan Reines)_
-   [`a3e7978`](https://github.com/stdlib-js/stdlib/commit/a3e79786217bf1c9a84875203251af82cc93a222) - **docs:** update markup _(by Athan Reines)_
-   [`fd9991b`](https://github.com/stdlib-js/stdlib/commit/fd9991b94b618d3adfd81f177ddda412388bf1df) - **fix:** remove conditional _(by Athan Reines)_
-   [`6fe6a73`](https://github.com/stdlib-js/stdlib/commit/6fe6a7362f3e6cc18790ee1c4f7388cbce187cb3) - **feat:** add `dtype` option support in `ndarray/flatten-by` [(#8094)](https://github.com/stdlib-js/stdlib/pull/8094) _(by Muhammad Haris, Athan Reines)_
-   [`9b660ce`](https://github.com/stdlib-js/stdlib/commit/9b660ceda07c2d62d1faccfe619da11579f631c6) - **test:** add `dtype` test _(by Athan Reines)_
-   [`6d74243`](https://github.com/stdlib-js/stdlib/commit/6d742438beb8e7fe0de4ecfbc82083da16a0a83c) - **fix:** ensure correct type when providing a `dtype` option _(by Athan Reines)_
-   [`0ed631d`](https://github.com/stdlib-js/stdlib/commit/0ed631d96dae3b796882c441f79505275afbc4c0) - **feat:** add `dtype` option support in `ndarray/flatten` [(#8091)](https://github.com/stdlib-js/stdlib/pull/8091) _(by Muhammad Haris, Athan Reines)_
-   [`724283b`](https://github.com/stdlib-js/stdlib/commit/724283b0bc5d2eb8bf48491c954c6a119330c1f5) - **feat:** add `ndarray/base/nullary-strided1d-dispatch-factory` [(#7828)](https://github.com/stdlib-js/stdlib/pull/7828) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`2743732`](https://github.com/stdlib-js/stdlib/commit/27437323cb1d22c53c91f152d6d05153630bc123) - **docs:** fix description _(by Athan Reines)_
-   [`c8652f3`](https://github.com/stdlib-js/stdlib/commit/c8652f3a3ca317179b46596787eb4db4966c154a) - **feat:** add `ndarray/flatten-by` [(#8078)](https://github.com/stdlib-js/stdlib/pull/8078) _(by Muhammad Haris, Athan Reines)_
-   [`57a9400`](https://github.com/stdlib-js/stdlib/commit/57a9400329d0570d2b25ad6b87d4d9a74d7fc28b) - **fix:** avoid strict equality check _(by Athan Reines)_
-   [`905019c`](https://github.com/stdlib-js/stdlib/commit/905019c024611308865950e3d1dd51c642176e82) - **docs:** fix grammar in function descriptions _(by Philipp Burckhardt)_
-   [`5dde2ff`](https://github.com/stdlib-js/stdlib/commit/5dde2ff115443aa143dd19022e5593e022401920) - **refactor:** use extended BLAS utility _(by Athan Reines)_
-   [`5396232`](https://github.com/stdlib-js/stdlib/commit/539623214add7405c45c70f16ef7ab001f5dc0e0) - **refactor:** use base utility _(by Athan Reines)_
-   [`24c59ca`](https://github.com/stdlib-js/stdlib/commit/24c59ca8f9c70b81c705f4cd981dfd4816c29137) - **feat:** add `broadcastArrayExceptDimensions` to namespace _(by Athan Reines)_
-   [`0afeede`](https://github.com/stdlib-js/stdlib/commit/0afeedeeaff3c0d7f394b79125d633454fa7f9e3) - **feat:** add `unaryAddonDispatch` to namespace _(by Athan Reines)_
-   [`8917ae2`](https://github.com/stdlib-js/stdlib/commit/8917ae2818c6864d62edc83cc5b74013d6dfc672) - **feat:** add `nullaryStrided1dDispatch` to namespace _(by Athan Reines)_
-   [`4da672a`](https://github.com/stdlib-js/stdlib/commit/4da672aa92eaebdef7407e74663126c7c2db6d4a) - **feat:** add `binaryReduceStrided1dDispatchFactory` to namespace _(by Athan Reines)_
-   [`c611553`](https://github.com/stdlib-js/stdlib/commit/c611553443ef655ec5f0ed8ab9dbe983b7248af1) - **feat:** add `binaryReduceStrided1dDispatch` to namespace _(by Athan Reines)_
-   [`154866d`](https://github.com/stdlib-js/stdlib/commit/154866dc56a678fbc3d349cd8d2964fe2ef2301d) - **feat:** add `binaryInputCastingDataType` to namespace _(by Athan Reines)_
-   [`f2c44fb`](https://github.com/stdlib-js/stdlib/commit/f2c44fb0b3c470367bb3f4ff8aef32eaf72e58c3) - **feat:** add `dtypes2enums` to namespace _(by Athan Reines)_
-   [`882ff45`](https://github.com/stdlib-js/stdlib/commit/882ff45ea084b274ef5efe3e8eed537300162ba6) - **feat:** add `ndarray/base/dtypes2enums` _(by Athan Reines)_
-   [`1e5c77a`](https://github.com/stdlib-js/stdlib/commit/1e5c77a53d8b81c99ca0be177b1e828dbfc12173) - **refactor:** use array utility _(by Athan Reines)_
-   [`351db28`](https://github.com/stdlib-js/stdlib/commit/351db2889ebd45eb0dc55efd4edb1e4d6e20daa7) - **refactor:** use array utility _(by Athan Reines)_
-   [`01bc84c`](https://github.com/stdlib-js/stdlib/commit/01bc84cc252dbb2e46ff575e10ceb45a9a19cb92) - **refactor:** use array utility _(by Athan Reines)_
-   [`997af88`](https://github.com/stdlib-js/stdlib/commit/997af882f60adc86118f03b0af433d0b2df78799) - **refactor:** use array utility _(by Athan Reines)_
-   [`cc715fa`](https://github.com/stdlib-js/stdlib/commit/cc715fa508b46f9bc8fbf516ce5185050adc4cf8) - **feat:** add `ndarray/base/binary-reduce-strided1d-dispatch-factory` [(#7950)](https://github.com/stdlib-js/stdlib/pull/7950) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`626b52b`](https://github.com/stdlib-js/stdlib/commit/626b52bc5f30d90237d82055095814a5f6e75546) - **docs:** remove comma _(by Athan Reines)_
-   [`0b84dbb`](https://github.com/stdlib-js/stdlib/commit/0b84dbba9791d2033079cecb12a33f9e66640e54) - **docs:** update description _(by Athan Reines)_
-   [`5ba8e94`](https://github.com/stdlib-js/stdlib/commit/5ba8e94230c744e76b6c13e5d534019bab83591f) - **docs:** update description _(by Athan Reines)_
-   [`6e295d6`](https://github.com/stdlib-js/stdlib/commit/6e295d6318d437bd1d139a9ef036195d09562c83) - **docs:** update description _(by Athan Reines)_
-   [`ce2a417`](https://github.com/stdlib-js/stdlib/commit/ce2a4171ac366e3023a240d01c154f8e9bfdfa5e) - **feat:** add `ndarray/base/binary-reduce-strided1d-dispatch` [(#7908)](https://github.com/stdlib-js/stdlib/pull/7908) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`794dcb3`](https://github.com/stdlib-js/stdlib/commit/794dcb39a1a97b958b56f2a56ada615344a0d993) - **docs:** fix examples _(by Athan Reines)_
-   [`725ba50`](https://github.com/stdlib-js/stdlib/commit/725ba500a8ac24922b4a764acd65a035a4993032) - **docs:** fix comment _(by Athan Reines)_
-   [`b937bc4`](https://github.com/stdlib-js/stdlib/commit/b937bc453930ccb515898c2e2040c65f9f9ae2ad) - **docs:** fix comment _(by Athan Reines)_
-   [`7ff8051`](https://github.com/stdlib-js/stdlib/commit/7ff805189d4e18714abb7ad430e409bae2db442b) - **docs:** fix comment _(by Athan Reines)_
-   [`29c6ea7`](https://github.com/stdlib-js/stdlib/commit/29c6ea7cc602a60ec0351b12dad6508f84a822ff) - **docs:** fix comment _(by Athan Reines)_
-   [`c8cc121`](https://github.com/stdlib-js/stdlib/commit/c8cc12198846d498a7999e0c0622fa4721f66e0d) - **docs:** fix comment _(by Athan Reines)_
-   [`17e89e8`](https://github.com/stdlib-js/stdlib/commit/17e89e85928ef1e38ad554975c62ea96c15c6c04) - **feat:** generate loops for mostly safe casts _(by Athan Reines)_
-   [`dcfeda4`](https://github.com/stdlib-js/stdlib/commit/dcfeda41070dee08be0ddd2be3d23d82b1658f4b) - **test:** fix broken tests due to upstream changes _(by Athan Reines)_
-   [`1829650`](https://github.com/stdlib-js/stdlib/commit/18296504e866597848ac12d2bd609ab8077372d2) - **test:** fix broken tests due to upstream changes _(by Athan Reines)_
-   [`d5e1c28`](https://github.com/stdlib-js/stdlib/commit/d5e1c28e6821d21da0b79090ebd3cf903f036aae) - **fix:** maintain floating-point precision _(by Athan Reines)_
-   [`b18f473`](https://github.com/stdlib-js/stdlib/commit/b18f47378813b1a5dd0f4d669913c86cdd525ce4) - **feat:** add `ndarray/base/unary-addon-dispatch` _(by Athan Reines)_
-   [`fb46eb4`](https://github.com/stdlib-js/stdlib/commit/fb46eb45105af0689c8f7089672340de742efedd) - **docs:** fix comment _(by Athan Reines)_
-   [`8983f46`](https://github.com/stdlib-js/stdlib/commit/8983f46c72781a991814dcf9a6e08db27cd12e39) - **fix:** use correct variable _(by Athan Reines)_
-   [`69e5523`](https://github.com/stdlib-js/stdlib/commit/69e5523ca6858e8488fe671f61b9a8c16e7044c7) - **fix:** use correct variable _(by Athan Reines)_
-   [`04c9415`](https://github.com/stdlib-js/stdlib/commit/04c941540b13db13db7f312a6f91dd120940cdc2) - **fix:** use correct variable _(by Athan Reines)_
-   [`5feedbc`](https://github.com/stdlib-js/stdlib/commit/5feedbcf7d1de8ab6259c96fa39a2fdc50e2c895) - **docs:** do not pass in options object to avoid cast error _(by Philipp Burckhardt)_
-   [`da9d08b`](https://github.com/stdlib-js/stdlib/commit/da9d08b99b9662e7421722b5c2af30f6bfb1bbf5) - **docs:** add missing require to TSDoc example code _(by Philipp Burckhardt)_
-   [`cfe870b`](https://github.com/stdlib-js/stdlib/commit/cfe870b5ab3798377068aba5e239bf50f730f116) - **feat:** add `ndarray/base/nullary-strided1d-dispatch` [(#7821)](https://github.com/stdlib-js/stdlib/pull/7821) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`e11eb77`](https://github.com/stdlib-js/stdlib/commit/e11eb777e6ca3c2f0b9bdccdffeee5cf25dac9f1) - **docs:** add empty intro section _(by Athan Reines)_
-   [`565ae6c`](https://github.com/stdlib-js/stdlib/commit/565ae6c872ce74c4853618182fc33c8a30371d42) - **docs:** update description _(by Athan Reines)_
-   [`d9d7221`](https://github.com/stdlib-js/stdlib/commit/d9d7221f237eefbf51e55782acc2d068f616d9ae) - **fix:** remove double semicolon in TypeScript example _(by Philipp Burckhardt)_
-   [`7944b3f`](https://github.com/stdlib-js/stdlib/commit/7944b3f8ddcaf5f073dd6f304c30d6f385f94d23) - **feat:** add `ndarray/flatten` [(#8021)](https://github.com/stdlib-js/stdlib/pull/8021) _(by Muhammad Haris, Athan Reines)_
-   [`4f0bbc6`](https://github.com/stdlib-js/stdlib/commit/4f0bbc61e1be1b422966710f4fd7a4a09e4605a6) - **bench:** remove `const` qualifiers _(by Athan Reines)_
-   [`ccbe916`](https://github.com/stdlib-js/stdlib/commit/ccbe91618e58d7955db65dcf29cdcb2651408857) - **fix:** remove stray include _(by Athan Reines)_
-   [`11c01f2`](https://github.com/stdlib-js/stdlib/commit/11c01f20be688370014f77248a2f6cf423dfbdc2) - **feat:** add `flattenShape` to namespace _(by Athan Reines)_
-   [`83e21a1`](https://github.com/stdlib-js/stdlib/commit/83e21a1df8d8a4eee47f055ee762ec048cc99364) - **feat:** add `ndarray/base/flatten-shape` _(by Athan Reines)_
-   [`266240f`](https://github.com/stdlib-js/stdlib/commit/266240fa85bf508e01e6583809a1cd49c229a8b2) - **feat:** add `ndarray/base/binary-input-casting-dtype` [(#7904)](https://github.com/stdlib-js/stdlib/pull/7904) _(by Gururaj Gurram, Athan Reines)_
-   [`4b805c3`](https://github.com/stdlib-js/stdlib/commit/4b805c31b957d75521e7d9ede972b0c6d85614ff) - **feat:** add `ndarray/fill-slice` [(#7911)](https://github.com/stdlib-js/stdlib/pull/7911) _(by Muhammad Haris, Athan Reines)_
-   [`1aebcbc`](https://github.com/stdlib-js/stdlib/commit/1aebcbc907b6ab1ed9760a08edfc5704c995faa3) - **test:** fix failing tests _(by Athan Reines)_
-   [`45cae52`](https://github.com/stdlib-js/stdlib/commit/45cae5273df53dbddc94ef799b9b09933ea1d9f4) - **test:** fix element access _(by Athan Reines)_
-   [`239b567`](https://github.com/stdlib-js/stdlib/commit/239b567f8984cd6cbc0c0719fee21574ea82dac7) - **test:** fix property name _(by Athan Reines)_
-   [`52807fc`](https://github.com/stdlib-js/stdlib/commit/52807fce11e6cb69dc6f7e82622844eada14d232) - **refactor:** consolidate overloads _(by Athan Reines)_
-   [`dab9a78`](https://github.com/stdlib-js/stdlib/commit/dab9a78e04f346de096fd66b9c5129d6123aab95) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`e74334e`](https://github.com/stdlib-js/stdlib/commit/e74334e2080a9956240f376147f5d072e63e7ca0) - **feat:** add `ndarray/base/broadcast-array-except-dimensions` [(#7853)](https://github.com/stdlib-js/stdlib/pull/7853) _(by Muhammad Haris, Athan Reines)_
-   [`b44e0a7`](https://github.com/stdlib-js/stdlib/commit/b44e0a71e52944270193e56c6cff4507bb085144) - **docs:** clean-up TSDoc examples _(by Philipp Burckhardt)_
-   [`2bcc0ba`](https://github.com/stdlib-js/stdlib/commit/2bcc0ba8dc6a3eee179e5e556bf4171afd35d3cf) - **feat:** add missing exports to `ndarray` namespaces _(by Philipp Burckhardt)_
-   [`50b84b5`](https://github.com/stdlib-js/stdlib/commit/50b84b54ffdfc65c9c92498f51120ef3a363a69e) - **feat:** add `ndarray/base/find` [(#7426)](https://github.com/stdlib-js/stdlib/pull/7426) _(by Muhammad Haris, Athan Reines)_
-   [`9be4cfa`](https://github.com/stdlib-js/stdlib/commit/9be4cfa08c56d4d736bece90bb713d339db3d9cc) - **docs:** update range to match the one used in example file _(by Philipp Burckhardt)_
-   [`b7b141b`](https://github.com/stdlib-js/stdlib/commit/b7b141b93a4d030ce23c6ebe50264bd910e5fdf2) - **feat:** add `ndarray/base/any-by` [(#7664)](https://github.com/stdlib-js/stdlib/pull/7664) _(by Muhammad Haris, Athan Reines)_
-   [`8e8e3a4`](https://github.com/stdlib-js/stdlib/commit/8e8e3a410a266afa887a1c9f9df7f98833bfa4ea) - **feat:** add `ndarray/with` [(#7971)](https://github.com/stdlib-js/stdlib/pull/7971) _(by Muhammad Haris, Athan Reines)_
-   [`3091a38`](https://github.com/stdlib-js/stdlib/commit/3091a3891a9bc2755cde60001cc45a1168fca6d9) - **refactor:** use utility _(by Athan Reines)_
-   [`f043c89`](https://github.com/stdlib-js/stdlib/commit/f043c893ac0fe9392f7b764167899a482d84708e) - **feat:** add `ndarray/base/nullary-strided1d` [(#7772)](https://github.com/stdlib-js/stdlib/pull/7772) _(by Muhammad Haris, Athan Reines)_
-   [`3174a3b`](https://github.com/stdlib-js/stdlib/commit/3174a3b0243e1976487cd1dea54decec9caaa3f8) - **feat:** add `ndarray/base/any` [(#7640)](https://github.com/stdlib-js/stdlib/pull/7640) _(by Muhammad Haris, Athan Reines)_
-   [`3b77033`](https://github.com/stdlib-js/stdlib/commit/3b7703363c530e1d485912a441c9ef36b14640cd) - **docs:** update example _(by Athan Reines)_
-   [`dd7b58d`](https://github.com/stdlib-js/stdlib/commit/dd7b58d5281732fc9ba4153d7f9bbc31a3766ed9) - **bench:** fix copy-paste mistake _(by Athan Reines)_
-   [`c4cc264`](https://github.com/stdlib-js/stdlib/commit/c4cc264996ce9f4241476c857c4c985fb6612c84) - **docs:** update markup _(by Athan Reines)_
-   [`8aea8a0`](https://github.com/stdlib-js/stdlib/commit/8aea8a04b6be1b2cb1ddc5dd15e76f4423a4f50b) - **chore:** fix C lint errors [(#7974)](https://github.com/stdlib-js/stdlib/pull/7974) _(by Geo Daoyu, Athan Reines)_
-   [`8a6dbd7`](https://github.com/stdlib-js/stdlib/commit/8a6dbd7bf692bcd9ce166a7370eda0a7410da3b0) - **docs:** fix example code and return annotation values _(by Philipp Burckhardt)_
-   [`73e569f`](https://github.com/stdlib-js/stdlib/commit/73e569fd71650dbd2c18ce3fec9c373767fcb027) - **fix:** address assignment bug _(by Athan Reines)_
-   [`b00978b`](https://github.com/stdlib-js/stdlib/commit/b00978b67f6f32f7f6a343f29685ff4da30bd89d) - **fix:** address assignment bug _(by Athan Reines)_
-   [`5efa5d7`](https://github.com/stdlib-js/stdlib/commit/5efa5d79b4e9348e431e35cbd2657982a78455cc) - **fix:** address assignment bug _(by Athan Reines)_
-   [`5bd6766`](https://github.com/stdlib-js/stdlib/commit/5bd6766b5f833dfeded978ddf8078909d6b526be) - **fix:** address assignment bug _(by Athan Reines)_
-   [`c42febe`](https://github.com/stdlib-js/stdlib/commit/c42febe4bb7062771a68d869eff02b40e3644f6d) - **feat:** add `ndarray/base/binary-reduce-strided1d` [(#7813)](https://github.com/stdlib-js/stdlib/pull/7813) _(by Gururaj Gurram, Athan Reines)_
-   [`cae1beb`](https://github.com/stdlib-js/stdlib/commit/cae1bebbed3f299a18e786a150625582b54763a2) - **fix:** address assignment bug _(by Athan Reines)_
-   [`f2f4cba`](https://github.com/stdlib-js/stdlib/commit/f2f4cba93e4b45064b4197f7c90f22abf8f3fb8c) - **fix:** address assignment bug _(by Athan Reines)_
-   [`7add020`](https://github.com/stdlib-js/stdlib/commit/7add0201c13e56a0381926ccfd4073c84eaf2ed4) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`07f7c05`](https://github.com/stdlib-js/stdlib/commit/07f7c0522c73e6ad9505e1d45035ae439344200d) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`f344466`](https://github.com/stdlib-js/stdlib/commit/f344466c6dcfb8f52d7f3148acaadd52772938da) - **test:** use .strictEqual() instead of .equal() and fix lint errors _(by Philipp Burckhardt)_
-   [`c894b66`](https://github.com/stdlib-js/stdlib/commit/c894b664661bfb87286304b24dd5a1758ae482b7) - **test:** use .strictEqual() instead of .equal() and fix lint errors _(by Philipp Burckhardt)_
-   [`77867ac`](https://github.com/stdlib-js/stdlib/commit/77867ac1767a186023f633dea30ddf860962aaed) - **docs:** remove trailing whitespace _(by Philipp Burckhardt)_
-   [`6eee151`](https://github.com/stdlib-js/stdlib/commit/6eee15199727d04e3757e66f38384e97b8a333da) - **style:** fix indentation in JSON files _(by Philipp Burckhardt)_
-   [`153c9c1`](https://github.com/stdlib-js/stdlib/commit/153c9c19e7e5bc138e18500cea598365d6df55d8) - **style:** fix indentation in JSON files _(by Philipp Burckhardt)_
-   [`09ffc3c`](https://github.com/stdlib-js/stdlib/commit/09ffc3c9d3609ca545f2e4509eb81151a10c45b1) - **docs:** fix example code in TS declaration files _(by Philipp Burckhardt)_
-   [`2c927e4`](https://github.com/stdlib-js/stdlib/commit/2c927e403da0ed8841b6ce19296262a88c9856e0) - **docs:** fix example code in TS declaration files _(by Philipp Burckhardt)_
-   [`fd9f8d2`](https://github.com/stdlib-js/stdlib/commit/fd9f8d2b7cb5d4a8c7f2a9cef97e7a0b246523f6) - **chore:** fix C lint errors [(#7769)](https://github.com/stdlib-js/stdlib/pull/7769) _(by Geo Daoyu)_
-   [`e7a0669`](https://github.com/stdlib-js/stdlib/commit/e7a0669e9a196f7d59a0937d1ee7076dbcd8256e) - **refactor:** normalize input ndarrays to ensure expected get/set methods _(by Athan Reines)_
-   [`51e49b8`](https://github.com/stdlib-js/stdlib/commit/51e49b83cdb5c0d37d9e64864d6319655518dc25) - **feat:** add `zip2views1d` to namespace _(by Athan Reines)_
-   [`36f3f0c`](https://github.com/stdlib-js/stdlib/commit/36f3f0cdf92b3a63c67c9ed79a2b9f15855d3800) - **feat:** add `ndarray/base/zip2views1d` _(by Athan Reines)_
-   [`724d6be`](https://github.com/stdlib-js/stdlib/commit/724d6be1abb00700577700905dd847f6ab98812d) - **feat:** add `array2ndarray` to namespace _(by Athan Reines)_
-   [`485fd08`](https://github.com/stdlib-js/stdlib/commit/485fd086608ee3b2457da777a8a9d6f0dcd28d94) - **feat:** add `ndarray/base/from-array` _(by Athan Reines)_
-   [`e4dd1ed`](https://github.com/stdlib-js/stdlib/commit/e4dd1ed8bf809ec7c8c34fd8c5dae03f5ed7cdf3) - **fix:** use correct name in package.json _(by Philipp Burckhardt)_
-   [`b8933b0`](https://github.com/stdlib-js/stdlib/commit/b8933b0c7fbabd051657132f49cb6eb603ad69db) - **docs:** fix return value description _(by Philipp Burckhardt)_
-   [`097c6fb`](https://github.com/stdlib-js/stdlib/commit/097c6fbd4f91e243d6c8a62f5e2abed0ee3d82df) - **chore:** fix C lint errors [(#7630)](https://github.com/stdlib-js/stdlib/pull/7630) _(by Geo Daoyu, Athan Reines)_
-   [`a937794`](https://github.com/stdlib-js/stdlib/commit/a937794d19a04066bdc0b63349283d2e0af5a350) - **docs:** update signature _(by Athan Reines)_
-   [`f5b05ea`](https://github.com/stdlib-js/stdlib/commit/f5b05eab62b82810bc657081dd4d97edf8c779a7) - **test:** add tests to `ndarray/base/some-by` [(#7305)](https://github.com/stdlib-js/stdlib/pull/7305) _(by Muhammad Haris, Athan Reines)_
-   [`e995411`](https://github.com/stdlib-js/stdlib/commit/e995411cf68fa5d1d0960ce0eff8d3dda3297cd8) - **test:** add tests to `ndarray/base/every-by` [(#7285)](https://github.com/stdlib-js/stdlib/pull/7285) _(by Muhammad Haris)_
-   [`15fa50d`](https://github.com/stdlib-js/stdlib/commit/15fa50ddc789259ce8c21fe70d85e26fbb54cf44) - **chore:** fix C lint errors [(#7568)](https://github.com/stdlib-js/stdlib/pull/7568) _(by Geo Daoyu, Athan Reines)_
-   [`8df8042`](https://github.com/stdlib-js/stdlib/commit/8df804279a206bd3b8f2e2fd7016170836ca9381) - **fix:** add newly supported data types _(by Philipp Burckhardt)_
-   [`76ea5a8`](https://github.com/stdlib-js/stdlib/commit/76ea5a8e8d964f78aa953ae4822345d3c1e3a6ae) - **feat:** add missing tests to `ndarray/base/includes` [(#7304)](https://github.com/stdlib-js/stdlib/pull/7304) _(by Muhammad Haris, Athan Reines)_
-   [`82ef59a`](https://github.com/stdlib-js/stdlib/commit/82ef59aadd8de578d9a57780108e3ff4cb440dfe) - **bench:** ensure values are within bounds _(by Athan Reines)_
-   [`bd03989`](https://github.com/stdlib-js/stdlib/commit/bd03989d684053a787d91f33dc9f7e5963d8f478) - **fix:** add missing table _(by Athan Reines)_
-   [`f7c56f9`](https://github.com/stdlib-js/stdlib/commit/f7c56f9f6bdc0a64518d7ed0def31c9a3753b206) - **feat:** add support for `float16`, `complex32`, `int64`, and `uint64` dtypes _(by Athan Reines)_
-   [`d979fb3`](https://github.com/stdlib-js/stdlib/commit/d979fb33794fae5c14e2bbc78a77387ab8a407cb) - **feat:** add support for `float16`, `complex32`, `int64`, and `uint64` dtypes _(by Athan Reines)_
-   [`6ccfa0f`](https://github.com/stdlib-js/stdlib/commit/6ccfa0fe61914f7812d55608d963affdb4500b2d) - **feat:** add support for `float16`, `complex32`, `int64`, and `uint64` dtypes _(by Athan Reines)_
-   [`64309b8`](https://github.com/stdlib-js/stdlib/commit/64309b8af78e2bb0e1841552024626d4f403a3ab) - **feat:** add support for `float16`, `complex32`, `int64`, and `uint64` dtypes _(by Athan Reines)_
-   [`3045045`](https://github.com/stdlib-js/stdlib/commit/30450455fd87ca90d4c020faadfdb42234ff5eec) - **docs:** update dtype list _(by Athan Reines)_
-   [`aa50d4a`](https://github.com/stdlib-js/stdlib/commit/aa50d4a9df711679416201559c4a0513281b874e) - **feat:** add 16-bit data types _(by Athan Reines)_
-   [`787d8da`](https://github.com/stdlib-js/stdlib/commit/787d8da9caf55181afa9e7d198f7622660397b7d) - **feat:** add half-precision data types _(by Athan Reines)_
-   [`9a4ffa0`](https://github.com/stdlib-js/stdlib/commit/9a4ffa071ed1a891b0520088ff8e6b5815142f20) - **feat:** add half-precision complex data type _(by Athan Reines)_
-   [`6540f29`](https://github.com/stdlib-js/stdlib/commit/6540f29cc83ec1fb172986f87e14730b5973e94f) - **feat:** add support for 16-bit data types _(by Athan Reines)_
-   [`1390cf3`](https://github.com/stdlib-js/stdlib/commit/1390cf3c36b931394e470c7ba4950399b249c5f9) - **feat:** add `isDataTypeString` to namespace _(by Athan Reines)_
-   [`0ef0986`](https://github.com/stdlib-js/stdlib/commit/0ef098649fc4c4d64d8b5c06316e0793d8974651) - **feat:** add `ndarray/base/assert/is-data-type-string` _(by Athan Reines)_
-   [`da1761d`](https://github.com/stdlib-js/stdlib/commit/da1761d4f0a218f85d7db082086709662a09df44) - **docs:** update namespace table of contents [(#7491)](https://github.com/stdlib-js/stdlib/pull/7491) _(by stdlib-bot)_
-   [`97834dd`](https://github.com/stdlib-js/stdlib/commit/97834ddd6f863bd8e9b30ce10966f5db8a1f48b2) - **remove:** remove `ndarray/base/unary-reduce-strided1d-struct` _(by Athan Reines)_
-   [`4115e86`](https://github.com/stdlib-js/stdlib/commit/4115e8662062db0f878fe9cf33293fbf308d352f) - **feat:** rename alias from `unaryReduceStrided1dToStruct` to `unaryReduceStrided1dAssignStruct` _(by Athan Reines)_
-   [`03299d1`](https://github.com/stdlib-js/stdlib/commit/03299d15a76284c8e22e357794686a837faefb7e) - **feat:** add `ndarray/base/unary-reduce-strided1d-assign-struct` _(by Athan Reines)_
-   [`708d82f`](https://github.com/stdlib-js/stdlib/commit/708d82f3743eb9e6433f517e54188a597068904e) - **docs:** update namespace table of contents [(#7479)](https://github.com/stdlib-js/stdlib/pull/7479) _(by stdlib-bot)_
-   [`636e9ba`](https://github.com/stdlib-js/stdlib/commit/636e9ba626fb59ebd2abe0fb5562fd34bca253d3) - **feat:** add `unaryReduceStrided1dToStruct` to namespace _(by Athan Reines)_
-   [`b8cacc1`](https://github.com/stdlib-js/stdlib/commit/b8cacc136fceed774024cbbe0c24fc07f2675636) - **docs:** add README and fix docs _(by Athan Reines)_
-   [`c2e0a60`](https://github.com/stdlib-js/stdlib/commit/c2e0a60dfb54b54cd60a1a3c510fec38abf74c49) - **test:** add initial test stub _(by Athan Reines)_
-   [`43a64a5`](https://github.com/stdlib-js/stdlib/commit/43a64a54569efd99a3c03654f56e8e533d59dcfb) - **docs:** add examples _(by Athan Reines)_
-   [`0f1545f`](https://github.com/stdlib-js/stdlib/commit/0f1545fc6d22ad051bdae2f081f26d1d56cc9538) - **feat:** add package entry point _(by Athan Reines)_
-   [`142e477`](https://github.com/stdlib-js/stdlib/commit/142e4774ab7acbd79e76ff5f9f6e0ae47f70dae4) - **feat:** add `factory` function _(by Athan Reines)_
-   [`a752e25`](https://github.com/stdlib-js/stdlib/commit/a752e25ef1735c0253d3d3feb95dda2d145d5f1e) - **feat:** add main entry point _(by Athan Reines)_
-   [`ba8eed7`](https://github.com/stdlib-js/stdlib/commit/ba8eed78f0ffcb83ba752cf3ee2a841e9cf1a4b6) - **feat:** add remaining kernels _(by Athan Reines)_
-   [`81ce090`](https://github.com/stdlib-js/stdlib/commit/81ce090ad67eac64691e78508cfdc447a99b9fd7) - **docs:** update comment _(by Athan Reines)_
-   [`af25b04`](https://github.com/stdlib-js/stdlib/commit/af25b04f00af720af3890f850dc5ea972d3711bb) - **feat:** add 6d blocked kernel _(by Athan Reines)_
-   [`c401a2a`](https://github.com/stdlib-js/stdlib/commit/c401a2a226b4589bf127cbb5e26e131a4aa39581) - **feat:** add 6d kernel _(by Athan Reines)_
-   [`2b3907f`](https://github.com/stdlib-js/stdlib/commit/2b3907fa3f5e2653f42d6be9b3ec3786880f4833) - **feat:** add 5d blocked kernel _(by Athan Reines)_
-   [`4e16eb2`](https://github.com/stdlib-js/stdlib/commit/4e16eb22dfe611c8649d40888fa4f1404bd6d329) - **feat:** add 5d kernel _(by Athan Reines)_
-   [`266d60a`](https://github.com/stdlib-js/stdlib/commit/266d60a3ec0b6d234f231c61e196a0ba0712dc79) - **feat:** add 4d blocked kernel _(by Athan Reines)_
-   [`22397d6`](https://github.com/stdlib-js/stdlib/commit/22397d61d7a0fdb3ae820434f6c256d1bb03dd09) - **feat:** add 4d kernel _(by Athan Reines)_
-   [`9942682`](https://github.com/stdlib-js/stdlib/commit/9942682d6e7ac1ab8f3a31a5868e3f32e2273d8a) - **feat:** add 3d blocked kernel _(by Athan Reines)_
-   [`6f4f47e`](https://github.com/stdlib-js/stdlib/commit/6f4f47e6d22ce8f9ae965d82112d229e19c7ca1f) - **feat:** add 3d kernel _(by Athan Reines)_
-   [`e152a98`](https://github.com/stdlib-js/stdlib/commit/e152a988d68f191b128cf5344812f423daee8099) - **feat:** add 2d blocked kernel _(by Athan Reines)_
-   [`bd392dc`](https://github.com/stdlib-js/stdlib/commit/bd392dcc6062a41edb281b4f87b70dc5485b9491) - **feat:** add nd kernel _(by Athan Reines)_
-   [`aa126ca`](https://github.com/stdlib-js/stdlib/commit/aa126cac3c9fccd378bb3a936f9b8bcb6f580651) - **docs:** add REPL help _(by Athan Reines)_
-   [`2cc4943`](https://github.com/stdlib-js/stdlib/commit/2cc4943bf4042480bc123365f3943bced574ae17) - **docs:** fix example _(by Athan Reines)_
-   [`94d843a`](https://github.com/stdlib-js/stdlib/commit/94d843af73c57022a0ebf76e8c5316fe1493f09c) - **docs:** fix example _(by Athan Reines)_
-   [`19385a6`](https://github.com/stdlib-js/stdlib/commit/19385a661da9d3460d7328e456b5b59347c908f7) - **docs:** fix example _(by Athan Reines)_
-   [`c90080b`](https://github.com/stdlib-js/stdlib/commit/c90080b29f28aabee615d9f72a13c78cc6581436) - **docs:** fix example _(by Athan Reines)_
-   [`f628312`](https://github.com/stdlib-js/stdlib/commit/f628312bf9eada1a982b2563d3aa65908e29a476) - **docs:** fix example _(by Athan Reines)_
-   [`c4b89f1`](https://github.com/stdlib-js/stdlib/commit/c4b89f114fba9a82c26d0e1610784fc2113f6c5e) - **refactor:** add function to resolve a reshape strategy _(by Athan Reines)_
-   [`6de44d2`](https://github.com/stdlib-js/stdlib/commit/6de44d2a564e2f01c974cf11c65eff0bba624083) - **refactor:** add function to set view offsets _(by Athan Reines)_
-   [`e86640c`](https://github.com/stdlib-js/stdlib/commit/e86640cfc69ab81fb3c9f21363cf6b695a69181f) - **refactor:** add function to resolve offsets _(by Athan Reines)_
-   [`ceae67b`](https://github.com/stdlib-js/stdlib/commit/ceae67bbc4cb19fdc314ac6cc301fb37613730aa) - **refactor:** add function to initialize array views _(by Athan Reines)_
-   [`3864776`](https://github.com/stdlib-js/stdlib/commit/38647769542d8a285c56f95bca47b5a528b45323) - **refactor:** add function to increment offsets _(by Athan Reines)_
-   [`4d30065`](https://github.com/stdlib-js/stdlib/commit/4d3006542bd1526d173c1d56833249b6a000bd62) - **feat:** add 2d kernel _(by Athan Reines)_
-   [`f65a6ef`](https://github.com/stdlib-js/stdlib/commit/f65a6ef86b94fee9ba3ae0e7c5848002c6a32c56) - **feat:** add 1d kernel _(by Athan Reines)_
-   [`c9b5f5e`](https://github.com/stdlib-js/stdlib/commit/c9b5f5ecac19ea4602086a9f7dbc9c34938fb13d) - **feat:** add 0d kernel _(by Athan Reines)_
-   [`6bc3cd0`](https://github.com/stdlib-js/stdlib/commit/6bc3cd01d5760daa41777a070aae6a9d6b476d44) - **docs:** update examples _(by Athan Reines)_
-   [`b1f7e33`](https://github.com/stdlib-js/stdlib/commit/b1f7e33277d00292ca5b45de636eaf80b3d45c22) - **feat:** add `ndarraylike2scalar` to namespace _(by Athan Reines)_
-   [`7a8bc40`](https://github.com/stdlib-js/stdlib/commit/7a8bc400fc2e1dd6a5edabc750bb75f4f665c041) - **feat:** add `ndarray/base/ndarraylike2scalar` _(by Athan Reines)_
-   [`1bb671f`](https://github.com/stdlib-js/stdlib/commit/1bb671f66c75cf8ec48146394fe2756831937853) - **refactor:** relax dtype type _(by Athan Reines)_
-   [`e6a8b55`](https://github.com/stdlib-js/stdlib/commit/e6a8b554a64663970ed6f56b16532222543ddefd) - **refactor:** relax dtype type _(by Athan Reines)_
-   [`b479fcf`](https://github.com/stdlib-js/stdlib/commit/b479fcfb90c9c9cd56cc0908b2a60a5302f1710f) - **test:** add missing tests to `ndarray/base/every` [(#7235)](https://github.com/stdlib-js/stdlib/pull/7235) _(by Muhammad Haris)_
-   [`3f4be91`](https://github.com/stdlib-js/stdlib/commit/3f4be91fd9025e696b72b5159fee981f47937c7f) - **docs:** update namespace table of contents [(#7433)](https://github.com/stdlib-js/stdlib/pull/7433) _(by stdlib-bot, Philipp Burckhardt)_
-   [`eac188f`](https://github.com/stdlib-js/stdlib/commit/eac188f4def9fa545e9e0cfcd5731a66337fcd1a) - **feat:** add support for struct data types _(by Athan Reines)_
-   [`99ecc69`](https://github.com/stdlib-js/stdlib/commit/99ecc6907e9c26dabe4dd8e8dfb3b08d10d622c3) - **feat:** add `isStructDataType` to namespace _(by Athan Reines)_
-   [`d20a2ea`](https://github.com/stdlib-js/stdlib/commit/d20a2ea2cba39ea485abb500861a1fdc2088a36c) - **feat:** add `ndarray/base/assert/is-struct-data-type` _(by Athan Reines)_
-   [`599c41f`](https://github.com/stdlib-js/stdlib/commit/599c41f5fb2ec89c381b7902319b779be8cc6bd5) - **docs:** remove extra empty lines [(#7405)](https://github.com/stdlib-js/stdlib/pull/7405) _(by stdlib-bot)_
-   [`3bc4c9f`](https://github.com/stdlib-js/stdlib/commit/3bc4c9f1bf064e7d07f3b2f62d8d0c3c1a305c05) - **chore:** fix C lint errors [(#7397)](https://github.com/stdlib-js/stdlib/pull/7397) _(by Lokesh Ranjan)_
-   [`c68bdbf`](https://github.com/stdlib-js/stdlib/commit/c68bdbf98a4bb5a85cc6f04c26bc43b49b3218b7) - **chore:** fix EditorConfig lint errors [(#7310)](https://github.com/stdlib-js/stdlib/pull/7310) _(by Deepak Singh)_
-   [`1782090`](https://github.com/stdlib-js/stdlib/commit/17820909290d01df1ee44cc370d18e74d76291d9) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3e432af`](https://github.com/stdlib-js/stdlib/commit/3e432af9104dae7dab407d3b8df14ae6c7f78310) - **chore:** fix EditorConfig lint errors [(#7226)](https://github.com/stdlib-js/stdlib/pull/7226) _(by Deepak Singh)_
-   [`4833ce6`](https://github.com/stdlib-js/stdlib/commit/4833ce619a3e26e217f6ae5db96fb3c6b3e4a604) - **docs:** update namespace table of contents [(#7243)](https://github.com/stdlib-js/stdlib/pull/7243) _(by stdlib-bot)_
-   [`71f1df4`](https://github.com/stdlib-js/stdlib/commit/71f1df4e7a7c70aa99e3ea52aaabaafa6d033878) - **docs:** update examples _(by Athan Reines)_
-   [`9b376ef`](https://github.com/stdlib-js/stdlib/commit/9b376effa2bcc564e59814df6bb609b40370c303) - **docs:** update examples _(by Athan Reines)_
-   [`da7f3a3`](https://github.com/stdlib-js/stdlib/commit/da7f3a3223a6f8cef6847d05ddc059825d93dbbd) - **docs:** fix require path _(by Athan Reines)_
-   [`9a30157`](https://github.com/stdlib-js/stdlib/commit/9a3015754f96452f5f205d91338bbc92def20249) - **feat:** add `unaryReduceStrided1dDispatchByFactory` to namespace _(by Athan Reines)_
-   [`50ebfa6`](https://github.com/stdlib-js/stdlib/commit/50ebfa6340bddbb7627195e27bdf7ece3a6f1198) - **feat:** add `unaryReduceStrided1dDispatchBy` to namespace _(by Athan Reines)_
-   [`64103e2`](https://github.com/stdlib-js/stdlib/commit/64103e22a2cf0fcad5914d53885d09e311fef6ee) - **feat:** add `ndarray/base/unary-reduce-strided1d-dispatch-by-factory` _(by Athan Reines)_
-   [`5b938ee`](https://github.com/stdlib-js/stdlib/commit/5b938eee513bfe9b1859cb2875aaed8d787daf74) - **docs:** update description _(by Athan Reines)_
-   [`34ed9af`](https://github.com/stdlib-js/stdlib/commit/34ed9af63e302a5f4a759c7ef9b4f048b3ef89d4) - **feat:** add `ndarray/base/unary-reduce-strided1d-dispatch-by` _(by Athan Reines)_
-   [`970b3be`](https://github.com/stdlib-js/stdlib/commit/970b3be65917ec995e5d8c0e06fbebd5870a4687) - **docs:** fix description _(by Athan Reines)_
-   [`c86cb96`](https://github.com/stdlib-js/stdlib/commit/c86cb96872dce4d7b508daf43886e10c0fedad8f) - **fix:** update require path _(by Athan Reines)_
-   [`0ddb52b`](https://github.com/stdlib-js/stdlib/commit/0ddb52b2f0719c4dce9aa2e5a7fd1d1112dae6e5) - **fix:** update require path _(by Athan Reines)_
-   [`dded8bb`](https://github.com/stdlib-js/stdlib/commit/dded8bb627d2634c2e244a9a74bc320511d66263) - **docs:** fix description _(by Athan Reines)_
-   [`03e5c54`](https://github.com/stdlib-js/stdlib/commit/03e5c54b90e538bee276484281d2e4553d7ec83e) - **docs:** update namespace table of contents [(#7233)](https://github.com/stdlib-js/stdlib/pull/7233) _(by stdlib-bot)_
-   [`2460ce8`](https://github.com/stdlib-js/stdlib/commit/2460ce82935de6512ee0979cc3b3918924af5ae1) - **feat:** add `unaryReduceStrided1dBy` to namespace _(by Athan Reines)_
-   [`b228b5e`](https://github.com/stdlib-js/stdlib/commit/b228b5e89da183b38160c6cd6f9908a07918dd09) - **feat:** add `ndarray/base/unary-reduce-strided1d-by` [(#7214)](https://github.com/stdlib-js/stdlib/pull/7214) _(by Muhammad Haris, Athan Reines)_
-   [`3f6c0ff`](https://github.com/stdlib-js/stdlib/commit/3f6c0ffd9568665b54d0547b0550b2c96505bed6) - **fix:** address increment bug _(by Athan Reines)_
-   [`4d29349`](https://github.com/stdlib-js/stdlib/commit/4d29349017e6d62d7f72aa0c3a86a24fdd83e86a) - **fix:** address increment bug _(by Athan Reines)_
-   [`d1f5820`](https://github.com/stdlib-js/stdlib/commit/d1f58208fc95174fcfce03f00df278a8190578de) - **fix:** address increment bug _(by Athan Reines)_
-   [`9a2b61d`](https://github.com/stdlib-js/stdlib/commit/9a2b61d04186d607367371e9ef345df179516692) - **docs:** update namespace table of contents [(#7187)](https://github.com/stdlib-js/stdlib/pull/7187) _(by stdlib-bot)_
-   [`495669a`](https://github.com/stdlib-js/stdlib/commit/495669aaf5064ff0043a6ceab9216a3b8c1c84f1) - **fix:** update assertion _(by Athan Reines)_
-   [`67e9602`](https://github.com/stdlib-js/stdlib/commit/67e9602131f6e714d98de70ce6809cd9d327b02f) - **feat:** add `someBy` to namespace _(by Athan Reines)_
-   [`cc66d3b`](https://github.com/stdlib-js/stdlib/commit/cc66d3b709812126709d2d6c8232ffc2dbd8b576) - **feat:** add `ndarray/some-by` [(#7145)](https://github.com/stdlib-js/stdlib/pull/7145) _(by Muhammad Haris, Athan Reines)_
-   [`b3d811d`](https://github.com/stdlib-js/stdlib/commit/b3d811d4d6ba1aed9aa1c5e012bba252c99929b6) - **refactor:** reorder expressions _(by Athan Reines)_
-   [`d76442e`](https://github.com/stdlib-js/stdlib/commit/d76442e623bf8b7e8e4d50b80e90315b84cbf771) - **refactor:** add missing assertion _(by Athan Reines)_
-   [`aec1d1b`](https://github.com/stdlib-js/stdlib/commit/aec1d1b77f2f320cf740954b3c8147b1c90aded7) - **chore:** add TODO _(by Athan Reines)_
-   [`f99ec78`](https://github.com/stdlib-js/stdlib/commit/f99ec78d011d093ea3a102371d615f636a643b0a) - **refactor:** add missing assertion _(by Athan Reines)_
-   [`e031b1b`](https://github.com/stdlib-js/stdlib/commit/e031b1b5d6c8993087b34770ae694ba11c23532a) - **docs:** fix comment _(by Athan Reines)_
-   [`bcfac3b`](https://github.com/stdlib-js/stdlib/commit/bcfac3b4e64b90de693948adfffe3658f9b99e99) - **docs:** update example _(by Athan Reines)_
-   [`dc302b7`](https://github.com/stdlib-js/stdlib/commit/dc302b712bee9871320887a4473c707512dc9196) - **test:** fix broken tests _(by Athan Reines)_
-   [`9168604`](https://github.com/stdlib-js/stdlib/commit/9168604c1138d438bee5c6856026cc36de35e705) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`49952f7`](https://github.com/stdlib-js/stdlib/commit/49952f7b2fbfdad1b20108aab89a34aeab73da48) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`d47c5ea`](https://github.com/stdlib-js/stdlib/commit/d47c5eab74c76573c9479de1bc7addf8a97483cb) - **docs:** update example _(by Athan Reines)_
-   [`0643a79`](https://github.com/stdlib-js/stdlib/commit/0643a7936cfa4d916eb52b0f4ad89964ceb70560) - **bench:** fix call signatures _(by Athan Reines)_
-   [`344834e`](https://github.com/stdlib-js/stdlib/commit/344834ebf6c9102b86aee2c7c45b9e60e8486576) - **refactor:** rename template parameter _(by Athan Reines)_
-   [`37070e8`](https://github.com/stdlib-js/stdlib/commit/37070e8d3748ba83f8fcbf41f5a3dc9a4f2bd2a8) - **bench:** refactor value generation _(by Athan Reines)_
-   [`2bec349`](https://github.com/stdlib-js/stdlib/commit/2bec349f607cc8fd3a4d05e6aca72c73b734c888) - **chore:** clean-up descriptions and comments _(by Athan Reines)_
-   [`0367f1d`](https://github.com/stdlib-js/stdlib/commit/0367f1d22be37c646f5a354c6c34ee3a755b3aeb) - **refactor:** fix error messages and use string interpolation _(by Athan Reines)_
-   [`f50db5b`](https://github.com/stdlib-js/stdlib/commit/f50db5b43e51607e188f38bd6fab7d0ad5098110) - **docs:** update namespace table of contents [(#7152)](https://github.com/stdlib-js/stdlib/pull/7152) _(by stdlib-bot)_
-   [`4f41317`](https://github.com/stdlib-js/stdlib/commit/4f413178393495c6fb1a25d9ebcfd90132013ea5) - **docs:** update comments _(by Athan Reines)_
-   [`63eaebc`](https://github.com/stdlib-js/stdlib/commit/63eaebc120e5588352cd7b78871eb5c1b736c9bc) - **docs:** update comment _(by Athan Reines)_
-   [`d48a363`](https://github.com/stdlib-js/stdlib/commit/d48a36343854a0d824eaa97ff49ac7e5727c7249) - **docs:** update comment _(by Athan Reines)_
-   [`64b7801`](https://github.com/stdlib-js/stdlib/commit/64b7801d3202b603b6014e0a065d0ddff2f9fce8) - **docs:** update comment _(by Athan Reines)_
-   [`77957f2`](https://github.com/stdlib-js/stdlib/commit/77957f2a9bb3d815b7bc92d07d3f6fdebce44f33) - **docs:** update examples _(by Athan Reines)_
-   [`e05819a`](https://github.com/stdlib-js/stdlib/commit/e05819abfe0fbf982469653a85add02159e8b122) - **feat:** add `someBy` to namespace _(by Athan Reines)_
-   [`350203f`](https://github.com/stdlib-js/stdlib/commit/350203f7cb6419700b7b07e558b677fb177828f8) - **feat:** add `ndarray/base/some-by` [(#7087)](https://github.com/stdlib-js/stdlib/pull/7087) _(by Muhammad Haris, Athan Reines)_
-   [`b933a8d`](https://github.com/stdlib-js/stdlib/commit/b933a8d4d5176d89e9efe541a65431275011a477) - **feat:** add `countIf` to namespace _(by Athan Reines)_
-   [`be08665`](https://github.com/stdlib-js/stdlib/commit/be08665312b7e55f04365176a4f6ea75aad8c70d) - **style:** enable lint rule _(by Athan Reines)_
-   [`d9244bc`](https://github.com/stdlib-js/stdlib/commit/d9244bc1788da997f3c7029291dc19ba1116f0cc) - **docs:** update examples _(by Athan Reines)_
-   [`f425761`](https://github.com/stdlib-js/stdlib/commit/f425761ec069b02489419f9982cc3f6f83799c53) - **docs:** update comment _(by Athan Reines)_
-   [`07508fb`](https://github.com/stdlib-js/stdlib/commit/07508fb8b65cdc3b48410eb7e49381e8664eaf7d) - **docs:** update comment _(by Athan Reines)_
-   [`590e26e`](https://github.com/stdlib-js/stdlib/commit/590e26e8ac570a5053220ac3dcc44c22b85c3d1b) - **docs:** update examples _(by Athan Reines)_
-   [`fcd6519`](https://github.com/stdlib-js/stdlib/commit/fcd6519615725f27183826568c4364b9ef47d073) - **docs:** update examples _(by Athan Reines)_
-   [`c2369c2`](https://github.com/stdlib-js/stdlib/commit/c2369c2800eb0d8a3aaf6dd05ce6d31dc154398e) - **docs:** update examples _(by Athan Reines)_
-   [`a1a33a8`](https://github.com/stdlib-js/stdlib/commit/a1a33a86b1276e0dab105dfea158f7bc1e36c756) - **docs:** update examples _(by Athan Reines)_
-   [`b2f3ce6`](https://github.com/stdlib-js/stdlib/commit/b2f3ce632558927b4a7b7c1931dd7e838462e8d6) - **docs:** update examples _(by Athan Reines)_
-   [`4e85371`](https://github.com/stdlib-js/stdlib/commit/4e853712ccdbcce3faf40291446fee3f9cfb3d7f) - **feat:** add `ndarray/count-if` _(by Athan Reines)_
-   [`02934dd`](https://github.com/stdlib-js/stdlib/commit/02934ddb2c30d40c07f4a8de4c7ef8e83b8c6757) - **docs:** update comment _(by Athan Reines)_
-   [`b98ce6e`](https://github.com/stdlib-js/stdlib/commit/b98ce6ed7551ce3232474ea17a31693528a56bca) - **docs:** fix note _(by Athan Reines)_
-   [`4049106`](https://github.com/stdlib-js/stdlib/commit/40491061117827e6d9ce80b60c73fd3cc0859bb6) - **feat:** add `countFalsy` to namespace _(by Athan Reines)_
-   [`ef3824d`](https://github.com/stdlib-js/stdlib/commit/ef3824dbdf18a2c7b3b5b27fa1fa395f7bf5928c) - **feat:** add `ndarray/count-falsy` _(by Athan Reines)_
-   [`dd4efd1`](https://github.com/stdlib-js/stdlib/commit/dd4efd1b69de5ef91139000a1dfd70f35a75ed74) - **feat:** add `countTruthy` to namespace _(by Athan Reines)_
-   [`328b07e`](https://github.com/stdlib-js/stdlib/commit/328b07ed9a9ceb43694b093e9befd2e76bae6cfd) - **feat:** add `ndarray/count-truthy` _(by Athan Reines)_
-   [`ee2b159`](https://github.com/stdlib-js/stdlib/commit/ee2b159ed8a4f1396f8ca0b66f39d6d69326ac9a) - **feat:** add `countIf` to namespace _(by Athan Reines)_
-   [`e1f67f1`](https://github.com/stdlib-js/stdlib/commit/e1f67f1a48d2b596ea19b2dd8433d67a122cc0fc) - **feat:** add `ndarray/base/count-if` _(by Athan Reines)_
-   [`a5f516c`](https://github.com/stdlib-js/stdlib/commit/a5f516c96d479568dca5099e24fe709977d3ec5b) - **chore:** fix EditorConfig lint errors [(#7137)](https://github.com/stdlib-js/stdlib/pull/7137) _(by Karan Vasudevamurthy)_
-   [`7615f51`](https://github.com/stdlib-js/stdlib/commit/7615f51e363ddd06950c778d49abc2c60308fa61) - **docs:** update namespace table of contents [(#7139)](https://github.com/stdlib-js/stdlib/pull/7139) _(by stdlib-bot)_
-   [`385ab25`](https://github.com/stdlib-js/stdlib/commit/385ab256cd1a74c103ed333727946183f9bf723c) - **chore:** fix EditorConfig lint errors [(#7118)](https://github.com/stdlib-js/stdlib/pull/7118) _(by Tushar Bhardwaj, Athan Reines, stdlib-bot)_
-   [`fe062d3`](https://github.com/stdlib-js/stdlib/commit/fe062d37148ed8c6f474fafb36904f01b5903156) - **feat:** add `countFalsy` to namespace _(by Athan Reines)_
-   [`6df26cb`](https://github.com/stdlib-js/stdlib/commit/6df26cb20720cc4d566f5667debe8c60cf706f8f) - **feat:** add `ndarray/base/count-falsy` _(by Athan Reines)_
-   [`d7ff4d9`](https://github.com/stdlib-js/stdlib/commit/d7ff4d95ef2cc594f26213c09c8930620f3ca8f0) - **docs:** update namespace table of contents [(#7116)](https://github.com/stdlib-js/stdlib/pull/7116) _(by stdlib-bot)_
-   [`4bbd8c3`](https://github.com/stdlib-js/stdlib/commit/4bbd8c3b489a7a170d00f1330051b526407f9194) - **docs:** update example _(by Athan Reines)_
-   [`cad5279`](https://github.com/stdlib-js/stdlib/commit/cad5279c2af21abc508e712ae31eb57a32a0e8bb) - **docs:** fix example _(by Athan Reines)_
-   [`e84dc6e`](https://github.com/stdlib-js/stdlib/commit/e84dc6e0b895e5b9247ffd8606e635d1f6867a20) - **style:** fix alignment _(by Athan Reines)_
-   [`737ae65`](https://github.com/stdlib-js/stdlib/commit/737ae657cece40efaf246fdc2a33e84bfa314fe3) - **feat:** add `unaryReduceSubarrayBy` to namespace _(by Athan Reines)_
-   [`6c567f0`](https://github.com/stdlib-js/stdlib/commit/6c567f0b8ae1c0987f30b08dc032dd0af800793d) - **feat:** add `countTruthy` to namespace _(by Athan Reines)_
-   [`63796c4`](https://github.com/stdlib-js/stdlib/commit/63796c4bc3bc0d3cef746b97ea92e286abbc78c7) - **feat:** add `ndarray/base/count-truthy` _(by Athan Reines)_
-   [`b00bebf`](https://github.com/stdlib-js/stdlib/commit/b00bebf69833c3e4de2c280472c166fc79cfaf44) - **docs:** fix examples _(by Athan Reines)_
-   [`7ecedc0`](https://github.com/stdlib-js/stdlib/commit/7ecedc01b6a480da62a659feb509c6f18c6d9d45) - **chore:** clean-up _(by Athan Reines)_
-   [`92cf47b`](https://github.com/stdlib-js/stdlib/commit/92cf47b704f75a6a0074d4ee3b5f65de0dd411b2) - **bench:** fix typo in filename _(by Athan Reines)_
-   [`11e6c60`](https://github.com/stdlib-js/stdlib/commit/11e6c608e47109a8576613435dc1c43ea2d9dbc8) - **bench:** fix typo in filename _(by Athan Reines)_
-   [`ff2a8c6`](https://github.com/stdlib-js/stdlib/commit/ff2a8c6de98066b13d14ee4a771f68fa8f99f586) - **docs:** update comment _(by Athan Reines)_
-   [`388d79e`](https://github.com/stdlib-js/stdlib/commit/388d79e99d05a7de27b193de72f46618ccba1241) - **docs:** update comment _(by Athan Reines)_
-   [`19164e7`](https://github.com/stdlib-js/stdlib/commit/19164e7d0f3cad9e5f3090ea12db115fda8628e9) - **docs:** update example _(by Athan Reines)_
-   [`34f6c88`](https://github.com/stdlib-js/stdlib/commit/34f6c88797418bf412b222450bd1659e43b7a7c1) - **docs:** update namespace table of contents [(#7105)](https://github.com/stdlib-js/stdlib/pull/7105) _(by stdlib-bot)_
-   [`138cc36`](https://github.com/stdlib-js/stdlib/commit/138cc36c180a676fc4ae8b675d77d58db8f02f26) - **feat:** add `Complex64Vector` to namespace _(by Athan Reines)_
-   [`50dac78`](https://github.com/stdlib-js/stdlib/commit/50dac7824c40e9cf5c10b0ee576f44fba8b191a5) - **feat:** add `ndarray/vector/complex64` _(by Athan Reines)_
-   [`0431d21`](https://github.com/stdlib-js/stdlib/commit/0431d211467c0ebfa57547a5da66f598870bbf33) - **feat:** add `Complex128Vector` to namespace _(by Athan Reines)_
-   [`0183f29`](https://github.com/stdlib-js/stdlib/commit/0183f293bf9a127899492ad80a87394e8b18afc1) - **feat:** add `ndarray/vector/complex128` _(by Athan Reines)_
-   [`cc20b2d`](https://github.com/stdlib-js/stdlib/commit/cc20b2de446f10e06216b84bdd5457ef473ffdd6) - **refactor:** update require path _(by Athan Reines)_
-   [`5149a37`](https://github.com/stdlib-js/stdlib/commit/5149a3789bf321b18b1636b838ab086175b6c2ca) - **feat:** add `ndarray/base/unary-reduce-subarray-by` [(#7008)](https://github.com/stdlib-js/stdlib/pull/7008) _(by Muhammad Haris, Athan Reines)_
-   [`89d9dc3`](https://github.com/stdlib-js/stdlib/commit/89d9dc316985aa3c194222afbf8146e58ff6d761) - **docs:** update namespace table of contents [(#7046)](https://github.com/stdlib-js/stdlib/pull/7046) _(by stdlib-bot)_
-   [`a300862`](https://github.com/stdlib-js/stdlib/commit/a300862d4f05d4d8bd85f1e235db93ad5d35a767) - **fix:** address increment bugs _(by Athan Reines)_
-   [`fab9873`](https://github.com/stdlib-js/stdlib/commit/fab9873a907807195f2f6673b5b97f09e383bd69) - **fix:** address index bug _(by Athan Reines)_
-   [`c8ed1f9`](https://github.com/stdlib-js/stdlib/commit/c8ed1f99772d36d99cf0d836a506c3c83f58c02c) - **docs:** fix description _(by Athan Reines)_
-   [`30e17f4`](https://github.com/stdlib-js/stdlib/commit/30e17f4a8ea63e7cad77946fc946a7c587781bb9) - **docs:** update descriptions _(by Athan Reines)_
-   [`a8d1b40`](https://github.com/stdlib-js/stdlib/commit/a8d1b40510aee43e3ce0e6e663ee79f149429390) - **test:** fix require path _(by Athan Reines)_
-   [`d002f3a`](https://github.com/stdlib-js/stdlib/commit/d002f3ae7d4f785a0d0d8c4c9f3b383776deea15) - **bench:** fix condition _(by Athan Reines)_
-   [`468d6f7`](https://github.com/stdlib-js/stdlib/commit/468d6f7247367a32f73738a0cf7dfda28126eac2) - **bench:** fix assertion _(by Athan Reines)_
-   [`54dc71e`](https://github.com/stdlib-js/stdlib/commit/54dc71e0ff4a2b5661d48a1bdee584507f66373f) - **feat:** add `every` and `includes` to namespace _(by Athan Reines)_
-   [`2349a6e`](https://github.com/stdlib-js/stdlib/commit/2349a6edf849f8f7093a77bbdeb2fdd7d9955f89) - **feat:** add `vector` to namespace _(by Athan Reines)_
-   [`1ab9f58`](https://github.com/stdlib-js/stdlib/commit/1ab9f58bcd109f19afd9ab08212d69bfe9d32bbe) - **feat:** add `ndarray/vector` namespace _(by Athan Reines)_
-   [`c08c18d`](https://github.com/stdlib-js/stdlib/commit/c08c18d74faca63932755275c9f9bc08742f1fe6) - **feat:** add `ndarray/vector/bool` _(by Athan Reines)_
-   [`34aa089`](https://github.com/stdlib-js/stdlib/commit/34aa08963d038cffbee304f6142f10dadfbf3d74) - **feat:** add `ndarray/vector/uint8c` _(by Athan Reines)_
-   [`1456ea8`](https://github.com/stdlib-js/stdlib/commit/1456ea8d4f5a3519811261ebbaf4760600a4bc6e) - **feat:** add `ndarray/vector/uint8` _(by Athan Reines)_
-   [`f9923b3`](https://github.com/stdlib-js/stdlib/commit/f9923b3b975f3fe14767d24dbd696bc704da762c) - **feat:** add `ndarray/vector/uint16` _(by Athan Reines)_
-   [`b7c276b`](https://github.com/stdlib-js/stdlib/commit/b7c276b5d4e32dd0409afb946319d4581b8f6ff1) - **feat:** add `ndarray/vector/uint32` _(by Athan Reines)_
-   [`3e6bb9d`](https://github.com/stdlib-js/stdlib/commit/3e6bb9d2c5d0977b0e101d89d6db13772aabb17c) - **feat:** add `ndarray/vector/int8` _(by Athan Reines)_
-   [`ea3f7af`](https://github.com/stdlib-js/stdlib/commit/ea3f7afc1eed9b9d6c7964b8e984dd1e205bcd24) - **feat:** add `ndarray/vector/int16` _(by Athan Reines)_
-   [`031fecf`](https://github.com/stdlib-js/stdlib/commit/031fecf3ade6e37cf1cda50ea30303cd922310b3) - **feat:** add `ndarray/vector/int32` _(by Athan Reines)_
-   [`2501de9`](https://github.com/stdlib-js/stdlib/commit/2501de9d60e1239dc54568fff1c6ecdf2770e3fa) - **feat:** add `ndarray/vector/float64` _(by Athan Reines)_
-   [`f75732b`](https://github.com/stdlib-js/stdlib/commit/f75732ba5e3117ae0f9336722834307243eca2be) - **docs:** update example _(by Athan Reines)_
-   [`5662f92`](https://github.com/stdlib-js/stdlib/commit/5662f920d833b3033ac24e38ef2a13b7506f7495) - **docs:** update example _(by Athan Reines)_
-   [`b599489`](https://github.com/stdlib-js/stdlib/commit/b5994896400e31d3850ba003a2eb016142bf6c9a) - **docs:** fix signature _(by Athan Reines)_
-   [`e8064cd`](https://github.com/stdlib-js/stdlib/commit/e8064cdc716fc9381a143620ef291722dba49228) - **feat:** add `ndarray/vector/float32` _(by Athan Reines)_
-   [`fbc6b85`](https://github.com/stdlib-js/stdlib/commit/fbc6b852fae5eb77c36e04208c4aad574d146459) - **docs:** fix comments _(by Athan Reines)_
-   [`5471fc4`](https://github.com/stdlib-js/stdlib/commit/5471fc4ca1505d407bc2f0cb13cea076c73341c5) - **docs:** fix descriptions _(by Athan Reines)_
-   [`7f4b555`](https://github.com/stdlib-js/stdlib/commit/7f4b555601081338bacc307c2a752ba9cd69107e) - **chore:** fix copyright year _(by Athan Reines)_
-   [`6ce1c71`](https://github.com/stdlib-js/stdlib/commit/6ce1c716ea44aded1b140b1a897fd866774b22d8) - **docs:** update examples _(by Athan Reines)_
-   [`384bc19`](https://github.com/stdlib-js/stdlib/commit/384bc19cdc6d91ddd4af97c2b1e5a4a0dac2b112) - **docs:** update examples _(by Athan Reines)_
-   [`aa0af9e`](https://github.com/stdlib-js/stdlib/commit/aa0af9ec8401bad45f0dcafaeea4b38fd0f60e16) - **chore:** add TODO _(by Athan Reines)_
-   [`30e2005`](https://github.com/stdlib-js/stdlib/commit/30e2005330c027b33d1386afacdacc50b3a46c77) - **test:** add tests _(by Athan Reines)_
-   [`63756c5`](https://github.com/stdlib-js/stdlib/commit/63756c5110a952dc6f7d874badb99f125312902a) - **test:** add tests _(by Athan Reines)_
-   [`01544ae`](https://github.com/stdlib-js/stdlib/commit/01544aef20deb6e2b8c6826462cd29916ce3e45b) - **test:** add tests _(by Athan Reines)_
-   [`b2cefbe`](https://github.com/stdlib-js/stdlib/commit/b2cefbe2b2192cb705b85c43ffac2f57ca782c42) - **feat:** add custom `valueOf` method _(by Athan Reines)_
-   [`848f226`](https://github.com/stdlib-js/stdlib/commit/848f226d45aad2d627453c8306ae192c75338ac3) - **feat:** add `factory` method _(by Athan Reines)_
-   [`d30fed0`](https://github.com/stdlib-js/stdlib/commit/d30fed0b3516e362f957aa15d1521b3b3fe6cefd) - **docs:** update examples _(by Athan Reines)_
-   [`916b907`](https://github.com/stdlib-js/stdlib/commit/916b9073d6cf82262233e835f9bbbaca26d685f0) - **feat:** add `ndarray/vector/ctor` _(by Athan Reines)_
-   [`9b8f3a8`](https://github.com/stdlib-js/stdlib/commit/9b8f3a8e51b449803b683c7bf394d498de479a5f) - **docs:** update namespace table of contents [(#6996)](https://github.com/stdlib-js/stdlib/pull/6996) _(by stdlib-bot)_
-   [`603ba97`](https://github.com/stdlib-js/stdlib/commit/603ba974c88f33cb73ba53c69435183ca535ded9) - **docs:** fix parameter names _(by Athan Reines)_
-   [`dcfb648`](https://github.com/stdlib-js/stdlib/commit/dcfb6488ac9624b23ec546f7c54a2da0156c6695) - **refactor:** use generalized utility for resolving loop data _(by Athan Reines)_
-   [`d8fe0d8`](https://github.com/stdlib-js/stdlib/commit/d8fe0d87591079990591bd5727abdabaa81cd265) - **bench:** update value generation and update examples _(by Athan Reines)_
-   [`9b0d852`](https://github.com/stdlib-js/stdlib/commit/9b0d8520418c2788d20d446b6a39471b6393a787) - **feat:** add `loopOrder` to namespace _(by Athan Reines)_
-   [`bdc9110`](https://github.com/stdlib-js/stdlib/commit/bdc91105259200e3ebb60aea16e918718301ce4b) - **feat:** add `ndarray/base/loop-interchange-order` _(by Athan Reines)_
-   [`09c158e`](https://github.com/stdlib-js/stdlib/commit/09c158e65824e081b5abef0454122e6c63a05586) - **docs:** update namespace table of contents [(#6987)](https://github.com/stdlib-js/stdlib/pull/6987) _(by stdlib-bot)_
-   [`c1805ef`](https://github.com/stdlib-js/stdlib/commit/c1805eface6e530b09bfc77c800b249e6b321b2c) - **test:** fix broken tests _(by Athan Reines)_
-   [`7ac3d7d`](https://github.com/stdlib-js/stdlib/commit/7ac3d7d0dbf2202eb1b1494ea91825fb46725df4) - **test:** remove console statements _(by Athan Reines)_
-   [`f3198d2`](https://github.com/stdlib-js/stdlib/commit/f3198d2c29a5832a62b5438ea293af2d84006151) - **temp:** add console statements to debug on CI _(by Athan Reines)_
-   [`a4f78ea`](https://github.com/stdlib-js/stdlib/commit/a4f78ea79e24bab68ce4f3381c8bc9fb685bd002) - **fix:** account for loop tiling when generating list of indices _(by Athan Reines)_
-   [`e9070c8`](https://github.com/stdlib-js/stdlib/commit/e9070c86a713054a38eb6ae7ec330049c20b961c) - **docs:** update copy _(by Athan Reines)_
-   [`7836149`](https://github.com/stdlib-js/stdlib/commit/78361499b7549bcca311892843d538d65c54a22d) - **docs:** add note and update copy _(by Athan Reines)_
-   [`65748be`](https://github.com/stdlib-js/stdlib/commit/65748bea9a961babc95ff0f63b08f785097c79f9) - **docs:** fix parameter name _(by Athan Reines)_
-   [`c67eb9f`](https://github.com/stdlib-js/stdlib/commit/c67eb9fb021a73f3417d80bf387f665e738b7135) - **docs:** update copy _(by Athan Reines)_
-   [`417fdb8`](https://github.com/stdlib-js/stdlib/commit/417fdb8670894d84425db01e10a4e3910dca0d7b) - **docs:** add notes _(by Athan Reines)_
-   [`99be29d`](https://github.com/stdlib-js/stdlib/commit/99be29d87a59460302f43792e0f24b4dbe128dab) - **fix:** account for loop tiling when generating list of indices _(by Athan Reines)_
-   [`9a1ee35`](https://github.com/stdlib-js/stdlib/commit/9a1ee35193c5c474720c58f34d9584f41108bc5c) - **fix:** account for loop tiling when generating list of indices _(by Athan Reines)_
-   [`9dbc485`](https://github.com/stdlib-js/stdlib/commit/9dbc4858e55015a26440f370643f322f4a63e41e) - **docs:** update namespace table of contents [(#6980)](https://github.com/stdlib-js/stdlib/pull/6980) _(by stdlib-bot)_
-   [`26d65cd`](https://github.com/stdlib-js/stdlib/commit/26d65cd0dc57249b45b35032a3c251e715a9b8ce) - **refactor:** use generalized utility _(by Athan Reines)_
-   [`b51882d`](https://github.com/stdlib-js/stdlib/commit/b51882d4f8acb7af8e93109c3b76ab36fcbb3b76) - **refactor:** use generalized utility _(by Athan Reines)_
-   [`e5ddc80`](https://github.com/stdlib-js/stdlib/commit/e5ddc80ad0e60653c61dfc8847ecc65dff6c69f2) - **feat:** add `outputDataType` to namespace _(by Athan Reines)_
-   [`5e7af03`](https://github.com/stdlib-js/stdlib/commit/5e7af03b8d27240b12f4fbf7bbad86ff57b64917) - **feat:** add `ndarray/base/output-dtype` _(by Athan Reines)_
-   [`1f3ebc8`](https://github.com/stdlib-js/stdlib/commit/1f3ebc857c1c4b98d4681867b0d738b572631bcd) - **feat:** add `promoteDataTypes` to namespace _(by Athan Reines)_
-   [`ec51b4f`](https://github.com/stdlib-js/stdlib/commit/ec51b4f38e6bb9a1ad1d6ee7a2d35d0516312e48) - **feat:** add `ndarray/base/promote-dtypes` _(by Athan Reines)_
-   [`ad9966a`](https://github.com/stdlib-js/stdlib/commit/ad9966a5d6c560c6a4b2c785f2caafdd472b8399) - **refactor:** reuse existing logic by building on `ndarray/base/unary-output-dtype` _(by Athan Reines)_
-   [`d2d6c1d`](https://github.com/stdlib-js/stdlib/commit/d2d6c1daa1671c5e174e815640efffe63c7f528f) - **refactor:** reduce code complexity by reducing branching logic _(by Athan Reines)_
-   [`0973f6f`](https://github.com/stdlib-js/stdlib/commit/0973f6fd8117253edf90c856b82c97b4e3a9181b) - **docs:** update namespace table of contents [(#6968)](https://github.com/stdlib-js/stdlib/pull/6968) _(by stdlib-bot)_
-   [`556e832`](https://github.com/stdlib-js/stdlib/commit/556e832729f770a48692fc796fb4d5c9b4b5ae34) - **feat:** add `unaryStrided1dDispatchFactory` to namespace _(by Athan Reines)_
-   [`1133bce`](https://github.com/stdlib-js/stdlib/commit/1133bceaec004d01bf20932b6334529dc7a79648) - **feat:** add `unaryStrided1dDispatch` to namespace _(by Athan Reines)_
-   [`8905452`](https://github.com/stdlib-js/stdlib/commit/890545242b456f9e6b85d744993d4e7c97cd0ae7) - **feat:** add `unaryStrided1d` to namespace _(by Athan Reines)_
-   [`5c8cd3f`](https://github.com/stdlib-js/stdlib/commit/5c8cd3f6a140e0698ff623334c05951d34ecd6c3) - **feat:** add `unaryReduceStrided1dDispatchFactory` to namespace _(by Athan Reines)_
-   [`53a52e9`](https://github.com/stdlib-js/stdlib/commit/53a52e9a773b443e13f39798746b55727053d92e) - **feat:** add `unaryReduceStrided1dDispatch` to namespace _(by Athan Reines)_
-   [`d6b451d`](https://github.com/stdlib-js/stdlib/commit/d6b451d5777547244a171595c5f09cccfa4d8dd3) - **feat:** add `unaryReduceStrided1d` to namespace _(by Athan Reines)_
-   [`3355982`](https://github.com/stdlib-js/stdlib/commit/33559820f55c0e1477017d2c09b2426f52659e1f) - **feat:** add `everyBy` to namespace _(by Athan Reines)_
-   [`afc6368`](https://github.com/stdlib-js/stdlib/commit/afc6368796cba9bbfb9a0182251212248f0edea9) - **feat:** add `binary` to namespace _(by Athan Reines)_
-   [`9501636`](https://github.com/stdlib-js/stdlib/commit/9501636c0d9198393a7aaf9691407402e80faead) - **feat:** add `binaryOutputDataType` to namespace _(by Athan Reines)_
-   [`99449d7`](https://github.com/stdlib-js/stdlib/commit/99449d7fbbd16dbea7436b75153cbdb38099d03f) - **feat:** add `ndarray/base/binary-output-dtype` _(by Athan Reines)_
-   [`48d8be1`](https://github.com/stdlib-js/stdlib/commit/48d8be17cb1fb81b2e30a0ce976391fcf622b4c3) - **test:** add tests _(by Athan Reines)_
-   [`5bb21e7`](https://github.com/stdlib-js/stdlib/commit/5bb21e71dd19df4153a9e4e10640fa74f1fb9a0a) - **test:** add tests for when strides are transposed _(by Athan Reines)_
-   [`ccb3f8e`](https://github.com/stdlib-js/stdlib/commit/ccb3f8e33a29e6a09074d8bc7e54f0a6fa88a022) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`53de942`](https://github.com/stdlib-js/stdlib/commit/53de94256d47d502f47da4af97c0dfeb6ceb086e) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`b1ed7bc`](https://github.com/stdlib-js/stdlib/commit/b1ed7bc33de9d21119087820e0002a8803d97203) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`7321e29`](https://github.com/stdlib-js/stdlib/commit/7321e294d995d496b35f24f253055190ae6a78d5) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`ed2d89f`](https://github.com/stdlib-js/stdlib/commit/ed2d89f2c0c0950bfb6fad6375296173a7aee0b9) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`f84a4f9`](https://github.com/stdlib-js/stdlib/commit/f84a4f981f22b7ac35f917941264e792f4ba854b) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`92b9956`](https://github.com/stdlib-js/stdlib/commit/92b99565374d44d5456a36871bd19a957e33a986) - **chore:** fix EditorConfig lint errors [(#6939)](https://github.com/stdlib-js/stdlib/pull/6939) _(by Geo Daoyu)_
-   [`3d355ab`](https://github.com/stdlib-js/stdlib/commit/3d355ab124de9c965171d08aebc8d14156fb9711) - **chore:** fix meta data _(by Athan Reines)_
-   [`79338a4`](https://github.com/stdlib-js/stdlib/commit/79338a45542acc87c31fb6ad7220b8ecab4c467d) - **chore:** update meta data _(by Athan Reines)_
-   [`f328b4f`](https://github.com/stdlib-js/stdlib/commit/f328b4f3b5bc69a79761c820e56c5849c7616dee) - **docs:** add README _(by Athan Reines)_
-   [`c713f5a`](https://github.com/stdlib-js/stdlib/commit/c713f5a247329781c52833ae42b7b86b5a585637) - **bench:** add 1d and 2d benchmarks _(by Athan Reines)_
-   [`ceb856d`](https://github.com/stdlib-js/stdlib/commit/ceb856d1e079781c58f713c2163b629cf561b963) - **test:** add 2d kernel tests _(by Athan Reines)_
-   [`4901ce8`](https://github.com/stdlib-js/stdlib/commit/4901ce89f5f80c080ec2db7d7f6e7405340fec1a) - **test:** add 1d kernel tests _(by Athan Reines)_
-   [`bcf1683`](https://github.com/stdlib-js/stdlib/commit/bcf1683a583934523896b342f8a1621d3aad9e1c) - **test:** add 0d kernel tests _(by Athan Reines)_
-   [`ae2b9a3`](https://github.com/stdlib-js/stdlib/commit/ae2b9a327b74ca7bdc03996cbb77a87053d19896) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`9bc10d4`](https://github.com/stdlib-js/stdlib/commit/9bc10d4dc2b9afe6b55ca2b6e17c165e9dd2a88d) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`ccc7890`](https://github.com/stdlib-js/stdlib/commit/ccc7890aee959303e2defbc627b32f66b18535eb) - **fix:** check for row-major value _(by Athan Reines)_
-   [`d066ec9`](https://github.com/stdlib-js/stdlib/commit/d066ec94f0484e735ea8025e7c9339f248c8d450) - **fix:** check for row-major value _(by Athan Reines)_
-   [`4795826`](https://github.com/stdlib-js/stdlib/commit/47958261521f7d00ccd325cb978e55af39b9cbe0) - **fix:** check for row-major value _(by Athan Reines)_
-   [`a8bac64`](https://github.com/stdlib-js/stdlib/commit/a8bac644b23c4413a566f309b43857ad779f05cc) - **fix:** check for row-major value _(by Athan Reines)_
-   [`7583774`](https://github.com/stdlib-js/stdlib/commit/7583774f4307a69b9e364a2e60c14ee034fa02a9) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`a616f66`](https://github.com/stdlib-js/stdlib/commit/a616f66172ea9e5ea730258daff8232f38675e39) - **refactor:** avoid duplicate computation _(by Athan Reines)_
-   [`1d2c4e2`](https://github.com/stdlib-js/stdlib/commit/1d2c4e2ef621e2304c5d855c4c8b6ed2f9e9e1ad) - **refactor:** avoid duplicate computation _(by Athan Reines)_
-   [`0fb7df7`](https://github.com/stdlib-js/stdlib/commit/0fb7df7fe84102add9858f53da605a6f2e0d42a9) - **docs:** document expected properties for accessor kernels _(by Athan Reines)_
-   [`529687d`](https://github.com/stdlib-js/stdlib/commit/529687d72291fe7c2f717e24bffe55130375139d) - **refactor:** avoid duplicate computation _(by Athan Reines)_
-   [`b9e9eca`](https://github.com/stdlib-js/stdlib/commit/b9e9eca93c4611a77122090ab8e589e6ba82e47b) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`1e0917b`](https://github.com/stdlib-js/stdlib/commit/1e0917b1bba1d273d93e8fa97cc8a060661bbbf0) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`92bf1a1`](https://github.com/stdlib-js/stdlib/commit/92bf1a12b2398ec5823eb3094bdc89f88d9876a7) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`742b7ec`](https://github.com/stdlib-js/stdlib/commit/742b7ec1f60fc811148afcea78cfc36dc1018e24) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`a19b8f2`](https://github.com/stdlib-js/stdlib/commit/a19b8f2405c62dd79247ef4c3a9a1cadda1f3576) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`f7cf8ed`](https://github.com/stdlib-js/stdlib/commit/f7cf8ed8066b7b2fe18a9b9bc6ed1226eb1cc1ea) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`f10dd8c`](https://github.com/stdlib-js/stdlib/commit/f10dd8ccbd1c245467d156a1b87f5eb2ba47e0ad) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`6c09182`](https://github.com/stdlib-js/stdlib/commit/6c09182156a8a7d13e52660e278b52d9d6b0166a) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`ca6378c`](https://github.com/stdlib-js/stdlib/commit/ca6378c56d971ae1c08f162bfda933b7b2fc04cf) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`25f29f8`](https://github.com/stdlib-js/stdlib/commit/25f29f85b888fd71646902ad9cda4f5f6aa62eff) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`3088dea`](https://github.com/stdlib-js/stdlib/commit/3088deabee417ce890ccb15e87066ef11c3f2305) - **test:** fix lint errors _(by Athan Reines)_
-   [`b9d3f03`](https://github.com/stdlib-js/stdlib/commit/b9d3f03a8fc45fa0f65dc1ded1a5b40125a0a0fb) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`ab22671`](https://github.com/stdlib-js/stdlib/commit/ab2267149121cf347c5be11d7bfc7ee64e4f663a) - **fix:** use resolved order when computing loop variables _(by Athan Reines)_
-   [`18036a4`](https://github.com/stdlib-js/stdlib/commit/18036a4b73cbae2f90f5ce929645d1eb769138dc) - **fix:** use resolved order when determining increment offsets _(by Athan Reines)_
-   [`ac7d5b4`](https://github.com/stdlib-js/stdlib/commit/ac7d5b41eeefdc2a27ffeb244442c2e29feb728c) - **refactor:** use assertion utility rather than hardcoded string _(by Athan Reines)_
-   [`2464b78`](https://github.com/stdlib-js/stdlib/commit/2464b78c6e164fd048d04d13d57a3ba44707cac9) - **docs:** remove import _(by Athan Reines)_
-   [`3ce09af`](https://github.com/stdlib-js/stdlib/commit/3ce09af9819ae7dbaad178179264fc84c5db5690) - **fix:** ensure separate array instance for each memory layout _(by Athan Reines)_
-   [`974d32e`](https://github.com/stdlib-js/stdlib/commit/974d32e3dcd93a5d44360e185a8c66ebbc3e5076) - **refactor:** use base array utility _(by Athan Reines)_
-   [`3dd8cb3`](https://github.com/stdlib-js/stdlib/commit/3dd8cb379ea22c4a92d610d146cdd662d3187e27) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`2e62223`](https://github.com/stdlib-js/stdlib/commit/2e6222321d2f7e50afa459c0dc815c56ec83fdf5) - **chore:** remove directory until we have actually added benchmarks _(by Athan Reines)_
-   [`b403898`](https://github.com/stdlib-js/stdlib/commit/b403898016bc31f1331765bb5bfbcab94f0e1692) - **test:** add initial tests _(by Athan Reines)_
-   [`590a7d9`](https://github.com/stdlib-js/stdlib/commit/590a7d9fc1e57249015e425c59201fc9e5daeb0c) - **docs:** add REPL help and TypeScript declarations _(by Athan Reines)_
-   [`903ffa2`](https://github.com/stdlib-js/stdlib/commit/903ffa2ffea01672dd401cfe3c210a525c484590) - **docs:** add example _(by Athan Reines)_
-   [`7c29c2d`](https://github.com/stdlib-js/stdlib/commit/7c29c2d3aea7b8d0396a77f6781d7d76bd7adde4) - **fix:** use computed order _(by Athan Reines)_
-   [`8722299`](https://github.com/stdlib-js/stdlib/commit/8722299df603836eaf1aba2404e833f77db4ed0b) - **fix:** use computed order _(by Athan Reines)_
-   [`e0a04fe`](https://github.com/stdlib-js/stdlib/commit/e0a04fe3cbdcab5adb4529158d2ccf085fb971a6) - **fix:** use computed order _(by Athan Reines)_
-   [`3fbb654`](https://github.com/stdlib-js/stdlib/commit/3fbb6542732cd06fc8d54b9bea5734261ab7c871) - **fix:** use computed order _(by Athan Reines)_
-   [`5fcde08`](https://github.com/stdlib-js/stdlib/commit/5fcde08f9cce69278aa50f7aff8c17d5222df0af) - **style:** disable lint rule _(by Athan Reines)_
-   [`aa86262`](https://github.com/stdlib-js/stdlib/commit/aa862629c2826d5f0b9e69c64264eea89ea1de7d) - **fix:** use computed order _(by Athan Reines)_
-   [`71e6a7f`](https://github.com/stdlib-js/stdlib/commit/71e6a7f82bcc08d20d09772ba0e99c825be191bf) - **fix:** use computed order _(by Athan Reines)_
-   [`23f47b4`](https://github.com/stdlib-js/stdlib/commit/23f47b4ef44cb8bbdc7009c403630d003af9c0a2) - **fix:** use computed order _(by Athan Reines)_
-   [`1473377`](https://github.com/stdlib-js/stdlib/commit/1473377ac4faecd7ff1448fb7972d851c3e8b2a8) - **fix:** use computed order _(by Athan Reines)_
-   [`713a42f`](https://github.com/stdlib-js/stdlib/commit/713a42f2252e401fef5e90ec3111a26ef8d14aa5) - **chore:** add package meta data _(by Athan Reines)_
-   [`a95ac02`](https://github.com/stdlib-js/stdlib/commit/a95ac027b1e359e28c27929db51793cbb297cf52) - **feat:** add package entry point _(by Athan Reines)_
-   [`5358d7b`](https://github.com/stdlib-js/stdlib/commit/5358d7b9cd327ebbfa3cac61af5cd5684132ea88) - **feat:** add nd accessors kernel _(by Athan Reines)_
-   [`9d4bbdf`](https://github.com/stdlib-js/stdlib/commit/9d4bbdfd17d977eb6bc1429abd760abe9d436210) - **feat:** add 3d blocked accessors kernel _(by Athan Reines)_
-   [`8e5606b`](https://github.com/stdlib-js/stdlib/commit/8e5606b09d9969c198b4bf9f7aedd14eb003ff93) - **feat:** add 4d blocked accessors kernel _(by Athan Reines)_
-   [`83e4b14`](https://github.com/stdlib-js/stdlib/commit/83e4b14020459604d4ebc4ae8ff45c7ce24bd2f9) - **feat:** add 5d blocked accessors kernel _(by Athan Reines)_
-   [`b00bd71`](https://github.com/stdlib-js/stdlib/commit/b00bd7132b46a30f7650a883220006e7335c194d) - **feat:** add 6d blocked accessors kernel _(by Athan Reines)_
-   [`2e4f0bc`](https://github.com/stdlib-js/stdlib/commit/2e4f0bcddd78f39e692dcc52baeb0c4e5f054bde) - **feat:** add 7d blocked accessors kernel _(by Athan Reines)_
-   [`ef496b0`](https://github.com/stdlib-js/stdlib/commit/ef496b03e5e4d162a7e134fdff5097e8be8ec31d) - **feat:** add 8d blocked accessors kernel _(by Athan Reines)_
-   [`bcc4271`](https://github.com/stdlib-js/stdlib/commit/bcc427128fc6f2ef25d1c1a7ec46b772de84f8d0) - **feat:** add 9d blocked accessors kernel _(by Athan Reines)_
-   [`2792a62`](https://github.com/stdlib-js/stdlib/commit/2792a62c564bb67183e6c422eebd470f2c2d0387) - **feat:** add 10d blocked accessors kernel _(by Athan Reines)_
-   [`10f7656`](https://github.com/stdlib-js/stdlib/commit/10f76566fbc8135b21f5d957a6a5be20a5262d7e) - **feat:** add 2d blocked accessors kernel _(by Athan Reines)_
-   [`ab4f417`](https://github.com/stdlib-js/stdlib/commit/ab4f417df27d95b9f16ba8cb7cf01ecc55f75c58) - **feat:** add 10d blocked kernel _(by Athan Reines)_
-   [`5a37da9`](https://github.com/stdlib-js/stdlib/commit/5a37da9e140327674b12d58f310ebb61c6ebacba) - **feat:** add 9d blocked kernel _(by Athan Reines)_
-   [`907c8f4`](https://github.com/stdlib-js/stdlib/commit/907c8f4e128fa7e7abb9b6276ebb25db5ebf45e3) - **feat:** add 8d blocked kernel _(by Athan Reines)_
-   [`8500ee3`](https://github.com/stdlib-js/stdlib/commit/8500ee3ab7fead5be0c81a635e7378de658eed4e) - **feat:** add 7d block kernel _(by Athan Reines)_
-   [`8a2f7e2`](https://github.com/stdlib-js/stdlib/commit/8a2f7e29aba824e388fd12fdcde371d41c1eed0a) - **feat:** add 6d blocked kernel _(by Athan Reines)_
-   [`62bde63`](https://github.com/stdlib-js/stdlib/commit/62bde63d0d548122c2f5ea8d2f6391a8d0267dc6) - **feat:** add 5d blocked kernel _(by Athan Reines)_
-   [`e6dc6be`](https://github.com/stdlib-js/stdlib/commit/e6dc6be0a6b7ceef7e3ad03abdf38ae8c27cb752) - **feat:** add 4d blocked kernel _(by Athan Reines)_
-   [`e7f8179`](https://github.com/stdlib-js/stdlib/commit/e7f8179e4b8076402e87498ff55bf31a1b5daeca) - **feat:** add 3d blocked kernel _(by Athan Reines)_
-   [`f44eb41`](https://github.com/stdlib-js/stdlib/commit/f44eb41a8314b3f305d88617d26b78a4c7d7e888) - **fix:** provide z dtype _(by Athan Reines)_
-   [`ba6846b`](https://github.com/stdlib-js/stdlib/commit/ba6846b5a5b6b944f348bad07a1127cdd40da191) - **feat:** add 2d blocked kernel _(by Athan Reines)_
-   [`7010ff5`](https://github.com/stdlib-js/stdlib/commit/7010ff5c07472a02fa2cc68dae5ae3e9a96dd8cb) - **feat:** add 10d accessors kernel _(by Athan Reines)_
-   [`fdf57c8`](https://github.com/stdlib-js/stdlib/commit/fdf57c81c833a6db1c6540113bab326e47aee78a) - **feat:** add 9d accessors kernel _(by Athan Reines)_
-   [`c7aeb32`](https://github.com/stdlib-js/stdlib/commit/c7aeb32227e9aa7ad0551b95336532b589bfa12c) - **feat:** add 8d accessors kernel _(by Athan Reines)_
-   [`462ba1c`](https://github.com/stdlib-js/stdlib/commit/462ba1c49a1d8ab5105af53898bcc0424bdae5fd) - **feat:** add 7d accessors kernel _(by Athan Reines)_
-   [`4fe65c6`](https://github.com/stdlib-js/stdlib/commit/4fe65c64aa1882a49728b233ebeefd6cc821e920) - **feat:** add 6d accessors kernel _(by Athan Reines)_
-   [`9025425`](https://github.com/stdlib-js/stdlib/commit/90254253e00833630dadb7dab5544cc413f9f2fa) - **style:** disable lint rule _(by Athan Reines)_
-   [`964d21f`](https://github.com/stdlib-js/stdlib/commit/964d21f08ae155ea7409a3d6cb6a95eab1182bd8) - **feat:** add 5d accessors kernel _(by Athan Reines)_
-   [`d223b39`](https://github.com/stdlib-js/stdlib/commit/d223b3924044d55e09a530f6b141c7087f1fa364) - **feat:** add 4d accessors kernel _(by Athan Reines)_
-   [`12a9858`](https://github.com/stdlib-js/stdlib/commit/12a9858be8b89300b72ec80486a43564a97be05e) - **feat:** add 3d accessors kernel _(by Athan Reines)_
-   [`a18a916`](https://github.com/stdlib-js/stdlib/commit/a18a916546eb2c364be0a314a2caa291490f5561) - **feat:** add 2d accessors kernel _(by Athan Reines)_
-   [`18b91ff`](https://github.com/stdlib-js/stdlib/commit/18b91ffeee255d85ec8bf80c18f679711d71f9f0) - **feat:** add 1d accessors kernel _(by Athan Reines)_
-   [`cdac44a`](https://github.com/stdlib-js/stdlib/commit/cdac44a8150892bde67cc5e4e3823bdd175fda48) - **feat:** add 0d accessors kernel _(by Athan Reines)_
-   [`a9dd7d2`](https://github.com/stdlib-js/stdlib/commit/a9dd7d2da8dcb2a49f8ba1c87105714e4e89b45e) - **feat:** add nd kernel _(by Athan Reines)_
-   [`059e866`](https://github.com/stdlib-js/stdlib/commit/059e8663bd3b995bcfa611460b354ab70ba69c77) - **feat:** add 10 kernel _(by Athan Reines)_
-   [`3b7413a`](https://github.com/stdlib-js/stdlib/commit/3b7413a240746356763c5508797756f67b2f7f2f) - **feat:** add 9d kernel _(by Athan Reines)_
-   [`1372f84`](https://github.com/stdlib-js/stdlib/commit/1372f84c834e08501006ebc7e1b22fc5053d0779) - **feat:** add 8d kernel _(by Athan Reines)_
-   [`33822b7`](https://github.com/stdlib-js/stdlib/commit/33822b7385bff2697e3a6496f9874dc27793e70f) - **feat:** add 7d kernel _(by Athan Reines)_
-   [`b459438`](https://github.com/stdlib-js/stdlib/commit/b459438fae2ae7484e102639f737dd36ccf02fd8) - **feat:** add 6d kernel _(by Athan Reines)_
-   [`5ad453e`](https://github.com/stdlib-js/stdlib/commit/5ad453e52b68e90430abe40360443f52310de4c5) - **feat:** add 5d kernel _(by Athan Reines)_
-   [`2d4acfe`](https://github.com/stdlib-js/stdlib/commit/2d4acfe9dade003dce0c5a34d819956fe975ce09) - **feat:** add 4d kernel _(by Athan Reines)_
-   [`3c5c398`](https://github.com/stdlib-js/stdlib/commit/3c5c398099e4bd34b4f4e30661286d13b00102a2) - **feat:** add 3d kernel _(by Athan Reines)_
-   [`6ad8db8`](https://github.com/stdlib-js/stdlib/commit/6ad8db8af20aac64755f89d1142ea7290b435b87) - **feat:** add 2d kernel _(by Athan Reines)_
-   [`b55f6f7`](https://github.com/stdlib-js/stdlib/commit/b55f6f7ea07120361a6af7762631157ea20e7b93) - **feat:** add `1d` kernel _(by Athan Reines)_
-   [`4ebe3c8`](https://github.com/stdlib-js/stdlib/commit/4ebe3c8d9fe099b9b9daaa03459f52a21bbedd27) - **feat:** add 0d kernel _(by Athan Reines)_
-   [`9990c87`](https://github.com/stdlib-js/stdlib/commit/9990c87f2b4d99bab6fc24a5376ac69c1b160db1) - **docs:** update note _(by Athan Reines)_
-   [`6eafecd`](https://github.com/stdlib-js/stdlib/commit/6eafecd48801dd4bcb20626341c998adfdcb3d32) - **docs:** update note _(by Athan Reines)_
-   [`2369aeb`](https://github.com/stdlib-js/stdlib/commit/2369aebf8699a768a88b018c166ad220a108589f) - **docs:** update note _(by Athan Reines)_
-   [`ee7d10d`](https://github.com/stdlib-js/stdlib/commit/ee7d10d4b989f11f10b355be7d5b7cad5d84e2a0) - **docs:** update note _(by Athan Reines)_
-   [`e1e45f6`](https://github.com/stdlib-js/stdlib/commit/e1e45f6323aa212a1ae7bbc0ac584131f7c87805) - **chore:** fix EditorConfig lint errors [(#6860)](https://github.com/stdlib-js/stdlib/pull/6860) _(by Geo Daoyu)_
-   [`6bf62ef`](https://github.com/stdlib-js/stdlib/commit/6bf62efb7fde322edbdf4e0b46a74473dbd62d60) - **refactor:** update error message _(by Athan Reines)_
-   [`6464a4b`](https://github.com/stdlib-js/stdlib/commit/6464a4ba00ba9579a2da77a0e2282a0f03bfdc01) - **docs:** update namespace table of contents [(#6828)](https://github.com/stdlib-js/stdlib/pull/6828) _(by stdlib-bot)_
-   [`25abfc6`](https://github.com/stdlib-js/stdlib/commit/25abfc67b400f646304fa1f10b239a051f6569f6) - **refactor:** support non-built-in shape and strides objects _(by Athan Reines)_
-   [`b087d7b`](https://github.com/stdlib-js/stdlib/commit/b087d7b801c7cae56cb39587b295fb7433638405) - **feat:** add support for enforcing traversal order _(by Athan Reines)_
-   [`d1bc036`](https://github.com/stdlib-js/stdlib/commit/d1bc0365ded44eefb0073b8ae9bf582041b49be5) - **feat:** add support for enforcing traversal order _(by Athan Reines)_
-   [`aa7edbf`](https://github.com/stdlib-js/stdlib/commit/aa7edbf50d41cdea1f28b13537f2810fa84ef3c7) - **feat:** add support for enforcing traversal order _(by Athan Reines)_
-   [`ccba75e`](https://github.com/stdlib-js/stdlib/commit/ccba75ea9ec47fe7ccc85f87dff6c9759294094e) - **fix:** address off-by-one error _(by Athan Reines)_
-   [`954292d`](https://github.com/stdlib-js/stdlib/commit/954292d127bf5dfd360df92ab5e73bac33a9b673) - **fix:** address off-by-one error _(by Athan Reines)_
-   [`f3e3561`](https://github.com/stdlib-js/stdlib/commit/f3e3561a46cca1fbb13c0a1b5eb5f5475ef9b032) - **fix:** address off-by-one error _(by Athan Reines)_
-   [`9db35a0`](https://github.com/stdlib-js/stdlib/commit/9db35a046ad390bb8d781c43641dc1b01fe20cbf) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`abc70f7`](https://github.com/stdlib-js/stdlib/commit/abc70f761f409120b8a44de8023bcab6138c9cc9) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`7507be0`](https://github.com/stdlib-js/stdlib/commit/7507be008cc27aa0c74770a29cd4b4507eca6745) - **refactor:** replace policy string argument with a policy object _(by Athan Reines)_
-   [`f0602e3`](https://github.com/stdlib-js/stdlib/commit/f0602e31fcfab3c05954ac9b3d37ae01d3f51b6b) - **refactor:** replace policy string argument with a policy object _(by Athan Reines)_
-   [`bdc7714`](https://github.com/stdlib-js/stdlib/commit/bdc7714ba936acb59f48e22bc8773bb2eb51e9a1) - **docs:** fix grammar _(by Athan Reines)_
-   [`524b0ff`](https://github.com/stdlib-js/stdlib/commit/524b0ff24c657f76c638191ce996fdd99002b4f7) - **docs:** add use cases and notes _(by Athan Reines)_
-   [`9f35a29`](https://github.com/stdlib-js/stdlib/commit/9f35a299838dee39db10a82b498884bc045383bb) - **refactor:** replace policy string argument with a policy object _(by Athan Reines)_
-   [`a044e35`](https://github.com/stdlib-js/stdlib/commit/a044e354764d59dd965c90a4317f1b3898a83d6d) - **refactor:** replace policy string argument with a policy object _(by Athan Reines)_
-   [`19a94ba`](https://github.com/stdlib-js/stdlib/commit/19a94ba6becae6ee0d021a1ad11af0bfa6ffa116) - **feat:** add `unaryInputCastingDataType` to namespace _(by Athan Reines)_
-   [`c6195ff`](https://github.com/stdlib-js/stdlib/commit/c6195ff858e3ba8b90a0560dd0af753be76b5d44) - **feat:** add `ndarray/base/unary-input-casting-dtype` _(by Athan Reines)_
-   [`79f6ac4`](https://github.com/stdlib-js/stdlib/commit/79f6ac4a6aa789b2e012126b8b485c8173a89f11) - **fix:** accumulate in the default real-valued floating-point dtype _(by Athan Reines)_
-   [`e4a213e`](https://github.com/stdlib-js/stdlib/commit/e4a213e0070ca858adef9c759627173a2c91370b) - **test:** add tests for newly added output policies _(by Athan Reines)_
-   [`a127aaf`](https://github.com/stdlib-js/stdlib/commit/a127aaf3a0a12ec7f2ae62e5fbb2bed4d67f9794) - **feat:** add support for accumulation and index policies _(by Athan Reines)_
-   [`9459c45`](https://github.com/stdlib-js/stdlib/commit/9459c452bfd439f732c3eaa20c6ab257c64b10bd) - **test:** add test case _(by Athan Reines)_
-   [`0cf010e`](https://github.com/stdlib-js/stdlib/commit/0cf010ebd42bc5e06c935c023e41d98a2571300d) - **feat:** add accumulation input casting policy _(by Athan Reines)_
-   [`d97a6dc`](https://github.com/stdlib-js/stdlib/commit/d97a6dce7cbaaeec6168a853a70038d49ca3bf9c) - **feat:** add `isInputCastingPolicy` to namespace _(by Athan Reines)_
-   [`76720ca`](https://github.com/stdlib-js/stdlib/commit/76720ca15cf2ab2362923073da524e6d1b882afb) - **feat:** add `ndarray/base/assert/is-input-casting-policy` _(by Athan Reines)_
-   [`edbd922`](https://github.com/stdlib-js/stdlib/commit/edbd9221b2d935e924f94052cc3c22c55c112173) - **feat:** add `inputCastingPolicies` to namespace _(by Athan Reines)_
-   [`a4c7f4f`](https://github.com/stdlib-js/stdlib/commit/a4c7f4f5eed4b028a397e11a40e2c0cf80517703) - **feat:** add `ndarray/input-casting-policies` _(by Athan Reines)_
-   [`38de753`](https://github.com/stdlib-js/stdlib/commit/38de753fb6f02cb74f8ba6f4dd23b8232c378565) - **feat:** add logic supporting an accumulation policy _(by Athan Reines)_
-   [`2d63924`](https://github.com/stdlib-js/stdlib/commit/2d63924aea1ea500037ca025d8d405018907c8dd) - **docs:** update comment _(by Athan Reines)_
-   [`b9d5fc2`](https://github.com/stdlib-js/stdlib/commit/b9d5fc27dcdc1d57f94f63be1d05276c63025c14) - **docs:** update namespace table of contents [(#6819)](https://github.com/stdlib-js/stdlib/pull/6819) _(by stdlib-bot, Philipp Burckhardt)_
-   [`1bbc59f`](https://github.com/stdlib-js/stdlib/commit/1bbc59f31cd81f3058f6c568567acdbd8056526b) - **feat:** add `isBooleanIndexDataType` to namespace _(by Athan Reines)_
-   [`1281240`](https://github.com/stdlib-js/stdlib/commit/128124061f8609ef1a5eaec35e6872ee3e119671) - **feat:** add `ndarray/base/assert/is-boolean-index-data-type` _(by Athan Reines)_
-   [`13702c8`](https://github.com/stdlib-js/stdlib/commit/13702c885f2a27bc95d4d563ebd4ed27f10103cc) - **feat:** add `isMaskIndexDataType` to namespace _(by Athan Reines)_
-   [`0feae39`](https://github.com/stdlib-js/stdlib/commit/0feae395dfe2c602d11ce118387dbe9270b3a270) - **feat:** add `ndarray/base/assert/is-mask-index-data-type` _(by Athan Reines)_
-   [`9c59659`](https://github.com/stdlib-js/stdlib/commit/9c59659f08f6ce5e52a8ae97ed9840391832ac36) - **feat:** add `isIntegerIndexDataType` to namespace _(by Athan Reines)_
-   [`262df73`](https://github.com/stdlib-js/stdlib/commit/262df739241e51bd92e21d5cb9168dc71972fec4) - **feat:** add `ndarray/base/assert/is-integer-index-data-type` _(by Athan Reines)_
-   [`a61e5b4`](https://github.com/stdlib-js/stdlib/commit/a61e5b4d222cbb72e236f6293279edc87641eb91) - **feat:** add `isIndexDataType` to namespace _(by Athan Reines)_
-   [`bd8958d`](https://github.com/stdlib-js/stdlib/commit/bd8958d43f54be203ffa1f6665a51f782a4aca6d) - **feat:** add `ndarray/base/assert/is-index-data-type` _(by Athan Reines)_
-   [`06667ad`](https://github.com/stdlib-js/stdlib/commit/06667ad3af114bad67b73ec1e78352044612186e) - **feat:** add accumulation and index data type policies _(by Athan Reines)_
-   [`ebe55b2`](https://github.com/stdlib-js/stdlib/commit/ebe55b2015d81d3b0f7288dc87451a2f0d362d47) - **fix:** update hash table _(by Athan Reines)_
-   [`e842143`](https://github.com/stdlib-js/stdlib/commit/e8421431fa8e811d57761310af0460c6f0ea37b5) - **refactor:** rename `indexing` to `index` and add defaults for specialized index data types _(by Athan Reines)_
-   [`2b5e9f1`](https://github.com/stdlib-js/stdlib/commit/2b5e9f129eb801afffded4df13b73dc4a5ae4963) - **refactor:** rename `indexing` to `index` and add specialized index data type kinds _(by Athan Reines)_
-   [`83b4397`](https://github.com/stdlib-js/stdlib/commit/83b4397ead81f62400301a333ada0882da688ee8) - **feat:** add default `indexing` data type _(by Athan Reines)_
-   [`a76c12c`](https://github.com/stdlib-js/stdlib/commit/a76c12c36a3ec2c34ca6d9798f7e72e42f6d0597) - **feat:** add `indexing` data type kind _(by Athan Reines)_
-   [`998cea3`](https://github.com/stdlib-js/stdlib/commit/998cea3de3266730ae7e35905faf5570df1a4b29) - **docs:** fix equality check _(by Athan Reines)_
-   [`5426105`](https://github.com/stdlib-js/stdlib/commit/5426105c564949702197dd622aab2e81cae79283) - **docs:** use C equality operator _(by Philipp Burckhardt)_
-   [`5fb7055`](https://github.com/stdlib-js/stdlib/commit/5fb70551ba3e223bbb24ca2166b81dbc4545786a) - **docs:** fix copy _(by Athan Reines)_
-   [`8aea263`](https://github.com/stdlib-js/stdlib/commit/8aea26357040a545433c325c662239e2aa43fec1) - **docs:** fix copy _(by Athan Reines)_
-   [`9ffa53e`](https://github.com/stdlib-js/stdlib/commit/9ffa53e1178f1e7c67f59d4d4e81e76602e4915b) - **docs:** update copy _(by Athan Reines)_
-   [`270d773`](https://github.com/stdlib-js/stdlib/commit/270d77340c33be953ec29ca4d1924fffdb18df0b) - **refactor:** modify dispatch table to support type signatures _(by Athan Reines)_
-   [`2b48dd6`](https://github.com/stdlib-js/stdlib/commit/2b48dd67916dc94703baac7f524b3136e8014f1c) - **refactor:** modify dispatch table to support type signatures _(by Athan Reines)_
-   [`a99a19f`](https://github.com/stdlib-js/stdlib/commit/a99a19f59967df65f528167c8754cad9aed4c6ae) - **docs:** fix copy _(by Athan Reines)_
-   [`03e37de`](https://github.com/stdlib-js/stdlib/commit/03e37de727a96025a60f60b910bd3029365b9bb6) - **refactor:** avoid unnecessary variable _(by Athan Reines)_
-   [`a520c93`](https://github.com/stdlib-js/stdlib/commit/a520c939390ec43739c53df7f7720a36cf9a56a5) - **docs:** update copy _(by Athan Reines)_
-   [`86165ae`](https://github.com/stdlib-js/stdlib/commit/86165ae550a1ada6f35aa760ab65c3f3e2440f7c) - **docs:** update copy _(by Athan Reines)_
-   [`db2ad49`](https://github.com/stdlib-js/stdlib/commit/db2ad49f2600daac6a52b0c73bd6de2246d3cd5a) - **chore:** add todo _(by Athan Reines)_
-   [`10cee20`](https://github.com/stdlib-js/stdlib/commit/10cee20847e51f75adc284d72a4908a2dc30c440) - **refactor:** remove unnecessary parameter _(by Athan Reines)_
-   [`128c03a`](https://github.com/stdlib-js/stdlib/commit/128c03a400dafdd695172ce2597b0ad7da54f795) - **refactor:** use similar calling signatures _(by Athan Reines)_
-   [`b43db40`](https://github.com/stdlib-js/stdlib/commit/b43db40273306f34ee9cde05d82c7fb9207aeb2b) - **fix:** ensure correct ndarray argument order where output ndarray should be second ndarray argument _(by Athan Reines)_
-   [`70909a2`](https://github.com/stdlib-js/stdlib/commit/70909a23604547f4430a729bf811dcc0ee999055) - **docs:** use consistent terms _(by Athan Reines)_
-   [`165c983`](https://github.com/stdlib-js/stdlib/commit/165c9830b22788f30213ae6e8df73bd2b683f332) - **docs:** use consistent terms _(by Athan Reines)_
-   [`ac10964`](https://github.com/stdlib-js/stdlib/commit/ac109649d1cfad63800282f0d509aff419bfeb33) - **fix:** ensure correct table validation _(by Athan Reines)_
-   [`d4f8189`](https://github.com/stdlib-js/stdlib/commit/d4f8189e03d81f54c5483ffb016ca967a3888565) - **refactor:** modify dispatch table to support type signatures _(by Athan Reines)_
-   [`d287f8e`](https://github.com/stdlib-js/stdlib/commit/d287f8e4a80211270e9fa96e05a17d6d1a9d2655) - **refactor:** modify dispatch table to support type signatures _(by Athan Reines)_
-   [`db7d60b`](https://github.com/stdlib-js/stdlib/commit/db7d60b388d19ab8a4b537ec3445f3181ef270b7) - **feat:** add `ndarray/base/unary-strided1d-dispatch-factory` _(by Athan Reines)_
-   [`3036ccc`](https://github.com/stdlib-js/stdlib/commit/3036cccd1db41f0093555d2b7c890bdbd6f07cdf) - **feat:** add `ndarray/base/unary-strided1d-dispatch` _(by Athan Reines)_
-   [`9c1e5c9`](https://github.com/stdlib-js/stdlib/commit/9c1e5c9b5b87643d31668a7a0b9c009413fa4c05) - **feat:** add `ndarray/base/unary-reduce-strided1d-dispatch-factory` _(by Athan Reines)_
-   [`a374c5a`](https://github.com/stdlib-js/stdlib/commit/a374c5a0a41ce15ea957d6fa92d0a6b7fe6baa1f) - **feat:** add `ndarray/base/unary-reduce-strided1d-dispatch` _(by Athan Reines)_
-   [`3be1d66`](https://github.com/stdlib-js/stdlib/commit/3be1d666a8dffa16c58b4ab1b4186e0f7b1b15f9) - **chore:** address commit comments for commit `a1e8f03` [(#6784)](https://github.com/stdlib-js/stdlib/pull/6784) _(by Devshree Bhati, stdlib-bot)_
-   [`e00f861`](https://github.com/stdlib-js/stdlib/commit/e00f86162891392508f20d212cf2b3b01f111203) - **refactor:** ensure iteration happens according to memory layout of input ndarray _(by Athan Reines)_
-   [`0216d98`](https://github.com/stdlib-js/stdlib/commit/0216d98429db599b577ac3b5dd89bc6b72902e1c) - **fix:** verify that input and output ndarrays have same number of dimensions _(by Athan Reines)_
-   [`d19823e`](https://github.com/stdlib-js/stdlib/commit/d19823e71c410b6f6ff1db39a70fdf83ed7e4267) - **refactor:** avoid mutating the list of views _(by Athan Reines)_
-   [`d923b6e`](https://github.com/stdlib-js/stdlib/commit/d923b6e9ae5449dd7d68bf267d498f968600e03b) - **refactor:** avoid mutating the list of views _(by Athan Reines)_
-   [`bd6213b`](https://github.com/stdlib-js/stdlib/commit/bd6213b8c0aceedc4681ef581768820ff1911e4e) - **refactor:** precompute shape and strides _(by Athan Reines)_
-   [`38e6862`](https://github.com/stdlib-js/stdlib/commit/38e6862ed900b11bde5596931df3adfd652118ee) - **refactor:** precompute shape and strides _(by Athan Reines)_
-   [`ad90a38`](https://github.com/stdlib-js/stdlib/commit/ad90a38e1d8eabd6476c7c086ac1f82f2742d386) - **fix:** ensure correct shape and strides _(by Athan Reines)_
-   [`1d0c130`](https://github.com/stdlib-js/stdlib/commit/1d0c13090eff8e9802ebd43c8628529309895b11) - **fix:** ensure correct shape and strides _(by Athan Reines)_
-   [`d389d89`](https://github.com/stdlib-js/stdlib/commit/d389d8905c302347394f2df9d9553b3d02d4c759) - **feat:** add `ndarray/base/unary-strided1d` _(by Athan Reines)_
-   [`4534d81`](https://github.com/stdlib-js/stdlib/commit/4534d81a85cc3b55592e807887a47c6aa233ac1b) - **docs:** update comment _(by Athan Reines)_
-   [`6223529`](https://github.com/stdlib-js/stdlib/commit/62235292bcb59d6ee9a1af4418aec6afee619f6d) - **docs:** remove unused import in example _(by Athan Reines)_
-   [`00450cc`](https://github.com/stdlib-js/stdlib/commit/00450cc5a91760e1d2aba09bb942bb0a84bc9157) - **feat:** add `ndarray/base/every-by` [(#6667)](https://github.com/stdlib-js/stdlib/pull/6667) _(by Muhammad Haris, Athan Reines)_
-   [`f7bb91c`](https://github.com/stdlib-js/stdlib/commit/f7bb91c2aa3b31c86ddd57cfd3396632c78d42c0) - **fix:** ensure support for zero-dimensional shapes _(by Athan Reines)_
-   [`046926b`](https://github.com/stdlib-js/stdlib/commit/046926b9a0ad4643802944ef110b1cfe1eb488c9) - **fix:** ensure support for zero-dimensional shapes _(by Athan Reines)_
-   [`b1d96c9`](https://github.com/stdlib-js/stdlib/commit/b1d96c95fce3e8692ec6cbb4436eacd1943a5528) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`f62c303`](https://github.com/stdlib-js/stdlib/commit/f62c303e990ecc605a34774772091dda14e3088f) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`86632f3`](https://github.com/stdlib-js/stdlib/commit/86632f3d1a2de336941303b32e994c870bcaeb71) - **fix:** check for duplicate indices _(by Athan Reines)_
-   [`07710f8`](https://github.com/stdlib-js/stdlib/commit/07710f849133f4414b37a19a96fb3ccdad7538d5) - **fix:** check for duplicate indices _(by Athan Reines)_
-   [`dcd9428`](https://github.com/stdlib-js/stdlib/commit/dcd9428900fbd2bdfe3505e71fa00ccd08a7efce) - **refactor:** fix argument _(by Athan Reines)_
-   [`867f172`](https://github.com/stdlib-js/stdlib/commit/867f172f951619f7ca087c25f7944954198fabb0) - **refactor:** fix argument _(by Athan Reines)_
-   [`9d6cd84`](https://github.com/stdlib-js/stdlib/commit/9d6cd84404f09e09f22721d4e3bd1d083b8f83b1) - **chore:** add TODO _(by Athan Reines)_
-   [`35612e9`](https://github.com/stdlib-js/stdlib/commit/35612e9369b15f22fc8be80a9da56cf73aee05d8) - **chore:** add TODO _(by Athan Reines)_
-   [`ca10e52`](https://github.com/stdlib-js/stdlib/commit/ca10e526a8d174acca07ea25631f3254a768690c) - **feat:** add `ndarray/base/unary-reduce-strided1d` _(by Athan Reines)_
-   [`999b4d7`](https://github.com/stdlib-js/stdlib/commit/999b4d7f258e8c9c20ef474b1839f62a9481c652) - **docs:** update note _(by Athan Reines)_
-   [`a032199`](https://github.com/stdlib-js/stdlib/commit/a03219903da3dce11a6a290890078a969841e582) - **docs:** update description _(by Athan Reines)_
-   [`29a39e8`](https://github.com/stdlib-js/stdlib/commit/29a39e8cb6562c29d96a91b3969ef35ae85b661a) - **chore:** update copyright year _(by Athan Reines)_
-   [`cdc66ce`](https://github.com/stdlib-js/stdlib/commit/cdc66ce1876b95dd8c23aa2f869aebe9b842e86e) - **fix:** remove unused parameters _(by Athan Reines)_
-   [`9485c2b`](https://github.com/stdlib-js/stdlib/commit/9485c2b14a159557d8d097c2cfbd106db12a2210) - **chore:** fix EditorConfig lint errors (issue #6663) [(#6672)](https://github.com/stdlib-js/stdlib/pull/6672) _(by Dipjyoti Das)_
-   [`f9d3b79`](https://github.com/stdlib-js/stdlib/commit/f9d3b793f4100fcf1c9b7391550d3264bb395b00) - **docs:** update related packages sections [(#6670)](https://github.com/stdlib-js/stdlib/pull/6670) _(by stdlib-bot)_
-   [`0ede0da`](https://github.com/stdlib-js/stdlib/commit/0ede0dafa46ddea7dfce7be63250ca9ae0c1c546) - **fix:** add missing imports in `ndarray/base/unary-reduce-subarray` [(#6642)](https://github.com/stdlib-js/stdlib/pull/6642) _(by Muhammad Haris)_
-   [`b2eef05`](https://github.com/stdlib-js/stdlib/commit/b2eef05de589bc6dafb0f462fa0088c2eb1bf26d) - **docs:** update namespace table of contents [(#6631)](https://github.com/stdlib-js/stdlib/pull/6631) _(by stdlib-bot)_
-   [`710e6dd`](https://github.com/stdlib-js/stdlib/commit/710e6dde3e7201cec996e3bdc70f8be3c0905416) - **refactor:** update signature to use `const` qualifier [(#6610)](https://github.com/stdlib-js/stdlib/pull/6610) _(by Pravesh Kunwar, Athan Reines)_
-   [`605c582`](https://github.com/stdlib-js/stdlib/commit/605c5828fe6efeae442d8df17d29404d2acb759f) - **fix:** update error message _(by Athan Reines)_
-   [`0836dce`](https://github.com/stdlib-js/stdlib/commit/0836dce5df85cb2cc185c65ca839aa99f30eb9e1) - **fix:** update error message _(by Athan Reines)_
-   [`a468fa8`](https://github.com/stdlib-js/stdlib/commit/a468fa85dd5a0bdf9bb98fd27fca221cac2cc465) - **feat:** add `every`, `includes`, `unaryAccumulate`, and `unaryReduceSubarray` to namespace [(#6605)](https://github.com/stdlib-js/stdlib/pull/6605) _(by Pravesh Kunwar)_
-   [`1ad09d5`](https://github.com/stdlib-js/stdlib/commit/1ad09d5c9437c763081275186e7517d3739da988) - **chore:** update package meta data [(#6576)](https://github.com/stdlib-js/stdlib/pull/6576) _(by stdlib-bot)_
-   [`b5bff35`](https://github.com/stdlib-js/stdlib/commit/b5bff35c7183d5ccd4cf0349c1a3be06b34e844f) - **docs:** update copy _(by Athan Reines)_
-   [`fccf762`](https://github.com/stdlib-js/stdlib/commit/fccf76232823c1bbbef2152aa3c1488210a5a12b) - **docs:** update copy _(by Athan Reines)_
-   [`3f4de77`](https://github.com/stdlib-js/stdlib/commit/3f4de77d333dea3962dec5f53858a4a2db86bd63) - **feat:** add `ndarray/includes` _(by Athan Reines)_
-   [`f0d205d`](https://github.com/stdlib-js/stdlib/commit/f0d205d7073055c7a69f1ba7ccee95671ab762ba) - **fix:** address indexing error _(by Athan Reines)_
-   [`043dc69`](https://github.com/stdlib-js/stdlib/commit/043dc69c76ea6780cbba2c223417fccda4685c7a) - **fix:** handle 0d edge case _(by Athan Reines)_
-   [`560e643`](https://github.com/stdlib-js/stdlib/commit/560e643d902d37529d503ba1c8bf5ac0dd88f926) - **chore:** fix EditorConfig lint errors [(#6549)](https://github.com/stdlib-js/stdlib/pull/6549) _(by Muhammad Taaha Tariq, Athan Reines)_
-   [`128019a`](https://github.com/stdlib-js/stdlib/commit/128019a60f5fde63b21804d5914dba020e5d53a4) - **docs:** update examples _(by Athan Reines)_
-   [`ac2b843`](https://github.com/stdlib-js/stdlib/commit/ac2b843dd8a6341d876c559cf8d79ab8bdf7ac46) - **bench:** fix invocations _(by Athan Reines)_
-   [`1e0863b`](https://github.com/stdlib-js/stdlib/commit/1e0863b926876e26ad82a3d28ead805326de30d4) - **bench:** add benchmarks _(by Athan Reines)_
-   [`4b9e117`](https://github.com/stdlib-js/stdlib/commit/4b9e11763d3684596e19cdb0ff8931dca41b49df) - **docs:** add README _(by Athan Reines)_
-   [`9635155`](https://github.com/stdlib-js/stdlib/commit/9635155b8986f7cdbbeda766741deaab6ff76567) - **docs:** add example _(by Athan Reines)_
-   [`5b99ffb`](https://github.com/stdlib-js/stdlib/commit/5b99ffb24c9dec39925e95e3a5992cef9283e4eb) - **docs:** fix text block _(by Athan Reines)_
-   [`63f96e4`](https://github.com/stdlib-js/stdlib/commit/63f96e40cc84ff4d4636701eaad7182a5eee325b) - **test:** add initial tests _(by Athan Reines)_
-   [`ba1be5d`](https://github.com/stdlib-js/stdlib/commit/ba1be5d4934296745fdbf2f45945ea4edaa302d8) - **docs:** add REPL help and TS declarations _(by Athan Reines)_
-   [`f48027c`](https://github.com/stdlib-js/stdlib/commit/f48027ca63fab9c8cec60137439a7c9a741360a0) - **docs:** fix description _(by Athan Reines)_
-   [`2ec7da5`](https://github.com/stdlib-js/stdlib/commit/2ec7da5371c0e94eec75db9374206753367761fd) - **feat:** add package entry point _(by Athan Reines)_
-   [`7631d15`](https://github.com/stdlib-js/stdlib/commit/7631d157dbaa53d165e84335c1c656504387c22c) - **feat:** add nd kernels _(by Athan Reines)_
-   [`9eb7bd3`](https://github.com/stdlib-js/stdlib/commit/9eb7bd359a705daeb1d2541db398e00d9c639786) - **feat:** add 9d kernels _(by Athan Reines)_
-   [`175e813`](https://github.com/stdlib-js/stdlib/commit/175e813a98369656c2bc3c5e3dfcbd2a6a78d207) - **feat:** add 8d kernels _(by Athan Reines)_
-   [`f13f725`](https://github.com/stdlib-js/stdlib/commit/f13f725463374ee53253ff45610ec68600b4f01d) - **feat:** add 7d kernels _(by Athan Reines)_
-   [`6bdf8aa`](https://github.com/stdlib-js/stdlib/commit/6bdf8aaf476c44183ac333f9bab349ec5b23cde9) - **feat:** add 6d kernels _(by Athan Reines)_
-   [`c907d71`](https://github.com/stdlib-js/stdlib/commit/c907d7194df26fab41665ec031de26d9c4716a99) - **feat:** add 5d kernels _(by Athan Reines)_
-   [`6c1ccd3`](https://github.com/stdlib-js/stdlib/commit/6c1ccd3f507367f7ffa9cb40c15fe360682fd294) - **chore:** add package meta data _(by Athan Reines)_
-   [`dab4993`](https://github.com/stdlib-js/stdlib/commit/dab49934d6adb33a90ec6661027f638075a8fa7b) - **feat:** add 4d kernels _(by Athan Reines)_
-   [`999d496`](https://github.com/stdlib-js/stdlib/commit/999d4968b54b50e41f1e0e3420afb87729b85b02) - **feat:** add 3d kernels _(by Athan Reines)_
-   [`27cd3d9`](https://github.com/stdlib-js/stdlib/commit/27cd3d90b12b3f98c1032fb7130aceeb54ecc345) - **feat:** add 2d kernels _(by Athan Reines)_
-   [`9dec091`](https://github.com/stdlib-js/stdlib/commit/9dec091d45d3c7272fc74267588891207a2f9048) - **feat:** add 1d kernels _(by Athan Reines)_
-   [`8bb576b`](https://github.com/stdlib-js/stdlib/commit/8bb576b6d3f4f6421f2a0065f36c24a223b9803d) - **feat:** add 10d kernels _(by Athan Reines)_
-   [`1392a91`](https://github.com/stdlib-js/stdlib/commit/1392a91b60c42b10757a4a2b187b58e648f8de98) - **feat:** add 0d kernels _(by Athan Reines)_
-   [`d2564c7`](https://github.com/stdlib-js/stdlib/commit/d2564c7c234ed2be3b8ea32ffa41cb937cc83289) - **docs:** update example _(by Athan Reines)_
-   [`d070f40`](https://github.com/stdlib-js/stdlib/commit/d070f4068364ed50c796c7961d9b7d967b2079ab) - **docs:** fix example _(by Athan Reines)_
-   [`13b7262`](https://github.com/stdlib-js/stdlib/commit/13b726232dfe12efc850f095633e373840f3e02a) - **chore:** fix EditorConfig lint errors [(#6541)](https://github.com/stdlib-js/stdlib/pull/6541) _(by Muhammad Taaha Tariq, Athan Reines)_
-   [`b98c6a9`](https://github.com/stdlib-js/stdlib/commit/b98c6a93187e39c2db3958a2b6be92c2d50be593) - **docs:** update related packages sections [(#6538)](https://github.com/stdlib-js/stdlib/pull/6538) _(by stdlib-bot)_
-   [`b2db775`](https://github.com/stdlib-js/stdlib/commit/b2db7759e0779037cea020e7c80ce91740257f46) - **chore:** fix EditorConfig lint error [(#6180)](https://github.com/stdlib-js/stdlib/pull/6180) _(by MANI, Athan Reines)_
-   [`5d57761`](https://github.com/stdlib-js/stdlib/commit/5d57761c446339e796d1add0c03b7febfa4253fd) - **chore:** fix EditorConfig lint errors [(#6178)](https://github.com/stdlib-js/stdlib/pull/6178) _(by MANI)_
-   [`a464a60`](https://github.com/stdlib-js/stdlib/commit/a464a60568b819f813aff054ba0c32476192d269) - **chore:** fix EditorConfig lint errors [(#6246)](https://github.com/stdlib-js/stdlib/pull/6246) _(by MANI, Athan Reines)_
-   [`d3289c3`](https://github.com/stdlib-js/stdlib/commit/d3289c3af88a698ed39ee5234c525cfec98c56f5) - **test:** use `zfill` rather than `gfill` to improve performance _(by Athan Reines)_
-   [`b96a6a2`](https://github.com/stdlib-js/stdlib/commit/b96a6a258f9c560073e252b9969095a12723074e) - **test:** add missing tests to `ndarray/base/unary` [(#5821)](https://github.com/stdlib-js/stdlib/pull/5821) _(by Muhammad Haris)_
-   [`998b3ba`](https://github.com/stdlib-js/stdlib/commit/998b3ba4e628e6d8564c6b33fe41925da2046b41) - **feat:** add missing kernels to `ndarray/base/unary-reduce-subarray` [(#6421)](https://github.com/stdlib-js/stdlib/pull/6421) _(by Muhammad Haris)_
-   [`89d16f9`](https://github.com/stdlib-js/stdlib/commit/89d16f95b188c5afb513af630134dd40cdad380b) - **chore:** fix JSON lint errors [(#6466)](https://github.com/stdlib-js/stdlib/pull/6466) _(by Sai Avinash)_
-   [`f0af2cb`](https://github.com/stdlib-js/stdlib/commit/f0af2cb05b0442f2ef20f5296cee2576191130e8) - **chore:** fix JavaScript lint errors [(#6463)](https://github.com/stdlib-js/stdlib/pull/6463) _(by lohithganni)_
-   [`b28f85a`](https://github.com/stdlib-js/stdlib/commit/b28f85a0469dd2f4ace20c220f6718cce912eaea) - **refactor:** use assertion utility to check for row-major order _(by Athan Reines)_
-   [`b47a8a7`](https://github.com/stdlib-js/stdlib/commit/b47a8a74795416cbf42790c89aedb5d1958c53b1) - **docs:** fix argument name _(by Athan Reines)_
-   [`fdf4cc1`](https://github.com/stdlib-js/stdlib/commit/fdf4cc10816de43b8a73890e1f93f1635104c79f) - **docs:** fix signature _(by Athan Reines)_
-   [`1e3aa40`](https://github.com/stdlib-js/stdlib/commit/1e3aa40c44b6d1fe63e8426c9c78ed00ffecc7f0) - **docs:** update copy _(by Athan Reines)_
-   [`74b7a03`](https://github.com/stdlib-js/stdlib/commit/74b7a03f171a8241edb737fbd59d7822023a2263) - **docs:** update copy _(by Athan Reines)_
-   [`eb9cf48`](https://github.com/stdlib-js/stdlib/commit/eb9cf4814a5902a7ca979b162977a43fc3bf17ce) - **bench:** fix duplicate assignment _(by Athan Reines)_
-   [`6f61b2d`](https://github.com/stdlib-js/stdlib/commit/6f61b2dfab95f59ff05a07769b777f5012e1c193) - **fix:** handle edge case when `dims=[]` _(by Athan Reines)_
-   [`ebb1ce8`](https://github.com/stdlib-js/stdlib/commit/ebb1ce814e9d9f56a93093c6997e5c0f4e927f2d) - **bench:** fix ndarray creation _(by Athan Reines)_
-   [`2690141`](https://github.com/stdlib-js/stdlib/commit/26901419b6a9b93f8e55216b4137e4a08ae57d28) - **feat:** add `ndarray/every` _(by Athan Reines)_
-   [`c533b6d`](https://github.com/stdlib-js/stdlib/commit/c533b6d0cf52949bc78141f23ebd58743f94a5a6) - **docs:** fix description _(by Athan Reines)_
-   [`7ed649e`](https://github.com/stdlib-js/stdlib/commit/7ed649eccd8436c1f34ff3583e0623e2228b9db0) - **bench:** rename files _(by Athan Reines)_
-   [`5768926`](https://github.com/stdlib-js/stdlib/commit/5768926be4fb253947f5d44bcf6b9d8bb5c75274) - **fix:** update error message _(by Athan Reines)_
-   [`bdf4246`](https://github.com/stdlib-js/stdlib/commit/bdf4246934e957faced935c2cda4b1f30b7ac9e9) - **refactor:** update error messages _(by Athan Reines)_
-   [`9934f2c`](https://github.com/stdlib-js/stdlib/commit/9934f2ceb44cbcdc02c27d9a1a5fc231e24b10ff) - **refactor:** only branch when `y` is backed by an accessor array _(by Athan Reines)_
-   [`7378f4d`](https://github.com/stdlib-js/stdlib/commit/7378f4db96fc059523a6f181388aa8f4fa202675) - **fix:** ensure support when providing no dimensions to reduce _(by Athan Reines)_
-   [`abbc923`](https://github.com/stdlib-js/stdlib/commit/abbc923faa3036bb6b2bce8446a56926ef26163d) - **docs:** add example _(by Athan Reines)_
-   [`91778b7`](https://github.com/stdlib-js/stdlib/commit/91778b7ca6ae2c6ee0c6017687426c3952d90098) - **fix:** handle scenario where a core dimension is zero _(by Athan Reines)_
-   [`9cb2473`](https://github.com/stdlib-js/stdlib/commit/9cb247321b8b2285713404fc4e43d43630163097) - **chore:** update directory list _(by Athan Reines)_
-   [`0fc4015`](https://github.com/stdlib-js/stdlib/commit/0fc401573e94e99adbd3c31d7067c28ee2d270a1) - **docs:** add README and repl help _(by Athan Reines)_
-   [`a331234`](https://github.com/stdlib-js/stdlib/commit/a33123481db5e24d5f0550b837b81bd0574d748e) - **test:** add initial test file _(by Athan Reines)_
-   [`6d21670`](https://github.com/stdlib-js/stdlib/commit/6d21670d117320f7bc77b2b3ad4ce2fc51dbdd75) - **chore:** update directory list _(by Athan Reines)_
-   [`935f698`](https://github.com/stdlib-js/stdlib/commit/935f698bd565928d3fc862dfdff14ab0e56aa478) - **feat:** add initial implementation for `ndarray/base/unary-reduce-subarray` _(by Athan Reines)_
-   [`ad7c705`](https://github.com/stdlib-js/stdlib/commit/ad7c7056b95d52aac386e81209fbcd7fe8eac81f) - **refactor:** format error message _(by Athan Reines)_
-   [`70bee88`](https://github.com/stdlib-js/stdlib/commit/70bee887bd024ca10b1676742e0f3b3051fa7b00) - **docs:** update namespace TypeScript declarations [(#6357)](https://github.com/stdlib-js/stdlib/pull/6357) _(by stdlib-bot)_
-   [`442efb4`](https://github.com/stdlib-js/stdlib/commit/442efb4980c95c38eb1333c1d7a38b5e2ab4d2ec) - **chore:** resolve lint errors _(by Athan Reines)_
-   [`3419f20`](https://github.com/stdlib-js/stdlib/commit/3419f20af1c819b14ab5ccf7b17379fa8f977399) - **chore:** resolve lint errors _(by Athan Reines)_
-   [`47f726c`](https://github.com/stdlib-js/stdlib/commit/47f726ce566a85f054035c662768653bae07d25a) - **chore:** resolve lint errors _(by Athan Reines)_
-   [`8aad405`](https://github.com/stdlib-js/stdlib/commit/8aad4050220ad7cff7b807f0913dcab3d8555fae) - **docs:** add markup _(by Athan Reines)_
-   [`f8c4dad`](https://github.com/stdlib-js/stdlib/commit/f8c4dad867ebdc2182267a2b6e6f97a004c0f6a0) - **docs:** add markup _(by Athan Reines)_
-   [`2e5d1fc`](https://github.com/stdlib-js/stdlib/commit/2e5d1fc2d31228deaf880f767324e73464a4ed65) - **docs:** update namespace table of contents [(#6339)](https://github.com/stdlib-js/stdlib/pull/6339) _(by stdlib-bot)_
-   [`d8f2acf`](https://github.com/stdlib-js/stdlib/commit/d8f2acf4d31d3da271e7d2074ffb40a6317c4a23) - **feat:** update namespace TypeScript declarations [(#6337)](https://github.com/stdlib-js/stdlib/pull/6337) _(by stdlib-bot)_
-   [`bb0671b`](https://github.com/stdlib-js/stdlib/commit/bb0671b5a497770bbf71f1c2315cafcbb75f4a73) - **refactor:** enforce mostly safe casts _(by Athan Reines)_
-   [`5cab853`](https://github.com/stdlib-js/stdlib/commit/5cab853c4f710e60d7dc1639e0cb5e9f00ad2134) - **refactor:** update to enforce mostly safe casts _(by Athan Reines)_
-   [`1a18317`](https://github.com/stdlib-js/stdlib/commit/1a183174f05d99bf78be477639df489493c01e2b) - **feat:** add `isScalarMostlySafeCompatible` to namespace _(by Athan Reines)_
-   [`6003449`](https://github.com/stdlib-js/stdlib/commit/600344933e2836421aa15fb89d62e9a0a9266bd6) - **feat:** add `ndarray/base/assert/is-scalar-mostly-safe-compatible` _(by Athan Reines)_
-   [`bc026be`](https://github.com/stdlib-js/stdlib/commit/bc026be819b804711432f11bbdbc369271a27a9b) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`41b3b21`](https://github.com/stdlib-js/stdlib/commit/41b3b214c891ac64926296439240e2bf5f85de3f) - **feat:** add `fillBy` to namespace _(by Athan Reines)_
-   [`da8a676`](https://github.com/stdlib-js/stdlib/commit/da8a676ef0097af7ad60e7379b52930e03d65c95) - **feat:** update namespace TypeScript declarations [(#6315)](https://github.com/stdlib-js/stdlib/pull/6315) _(by stdlib-bot)_
-   [`e5d835c`](https://github.com/stdlib-js/stdlib/commit/e5d835cb9acbd4597f255246fecd52f024212fbb) - **feat:** add `ndarray/fill-by` _(by Athan Reines)_
-   [`bb5117c`](https://github.com/stdlib-js/stdlib/commit/bb5117c314dcc31b3c7100eacb1a693198962e3b) - **docs:** update namespace table of contents [(#6317)](https://github.com/stdlib-js/stdlib/pull/6317) _(by stdlib-bot)_
-   [`54de8ff`](https://github.com/stdlib-js/stdlib/commit/54de8ff8a11f970858032265f2bc5caeba082479) - **fix:** update default type _(by Athan Reines)_
-   [`40fc3a2`](https://github.com/stdlib-js/stdlib/commit/40fc3a218445c34a667237cadb74ae9417cc0392) - **chore:** add TODO _(by Athan Reines)_
-   [`5e275bf`](https://github.com/stdlib-js/stdlib/commit/5e275bf225e7ea1cb233caef5336a062463342cb) - **feat:** add `fill` to namespace _(by Athan Reines)_
-   [`1aca9d3`](https://github.com/stdlib-js/stdlib/commit/1aca9d37e47e33c03b94bb5b128647c7387172e2) - **fix:** update type defn _(by Athan Reines)_
-   [`f475f78`](https://github.com/stdlib-js/stdlib/commit/f475f7891aa4103a113c9569902311d3570a2751) - **feat:** add `ndarray/fill` _(by Athan Reines)_
-   [`1e48327`](https://github.com/stdlib-js/stdlib/commit/1e48327f169d8cd8adf1177f92d5147077edbfe7) - **fix:** handle zero-dimensional ndarrays _(by Athan Reines)_
-   [`282d01f`](https://github.com/stdlib-js/stdlib/commit/282d01f86247ea1b4c8a3345493b6dc8ec034517) - **feat:** add `fillBy` to namespace _(by Athan Reines)_
-   [`d29b55f`](https://github.com/stdlib-js/stdlib/commit/d29b55fd2f01608cf9cbff68eb5b6dad4ca1722b) - **feat:** add `ndarray/base/fill-by` _(by Athan Reines)_
-   [`266a064`](https://github.com/stdlib-js/stdlib/commit/266a064a8cc55b100a00d2ad98c84820d8f17653) - **style:** fix spacing _(by Athan Reines)_
-   [`04f7752`](https://github.com/stdlib-js/stdlib/commit/04f77520acf685e9325bf4413be6da7543ed3cb5) - **refactor:** accommodate known array types for increased performance _(by Athan Reines)_
-   [`70d0be2`](https://github.com/stdlib-js/stdlib/commit/70d0be235297eecc69d8e7ec4aad484ac7d5aedc) - **test:** add 0d tests _(by Athan Reines)_
-   [`d761114`](https://github.com/stdlib-js/stdlib/commit/d761114ce6f6f74f0befb8c445e4632c0265c150) - **docs:** update descriptions _(by Athan Reines)_
-   [`59ab26d`](https://github.com/stdlib-js/stdlib/commit/59ab26d220e5950d2a4e1fa087602e73ce3e3b5b) - **docs:** add `c_x_as_z_x` example _(by Athan Reines)_
-   [`ae76c53`](https://github.com/stdlib-js/stdlib/commit/ae76c53f6559c382a9843c62f2b767b59e2554d9) - **docs:** add `z_x` example _(by Athan Reines)_
-   [`86cff92`](https://github.com/stdlib-js/stdlib/commit/86cff928cc8c5915782aa0c0b93063a93232f812) - **docs:** add `c_x` example _(by Athan Reines)_
-   [`f18745d`](https://github.com/stdlib-js/stdlib/commit/f18745d20d6b884c938e7705a3716b2c2fd143ce) - **docs:** add `s_x` example _(by Athan Reines)_
-   [`8e9d2a2`](https://github.com/stdlib-js/stdlib/commit/8e9d2a20687de20c270bf55954d7b4dd50348ed2) - **docs:** add `t_x_as_u_x` example _(by Athan Reines)_
-   [`219d06a`](https://github.com/stdlib-js/stdlib/commit/219d06a5fea5b198df3ed90c819785150154de8b) - **docs:** fix dtype _(by Athan Reines)_
-   [`9a8e36f`](https://github.com/stdlib-js/stdlib/commit/9a8e36ffe63f3e0f56e1aa50c5eca95afb2e7a60) - **docs:** add `k_x_as_i_x` example _(by Athan Reines)_
-   [`151d22e`](https://github.com/stdlib-js/stdlib/commit/151d22e924f6636065f2558bf76a4ca2fa85d153) - **docs:** add `u_x` example _(by Athan Reines)_
-   [`e8891b5`](https://github.com/stdlib-js/stdlib/commit/e8891b597ced936af5e56ce7c928b41bec87afa6) - **docs:** add `i_x` example _(by Athan Reines)_
-   [`20474dc`](https://github.com/stdlib-js/stdlib/commit/20474dce8d183aca11b2a6c78dc2e7eb04b2e7dd) - **docs:** update example _(by Athan Reines)_
-   [`d3f3847`](https://github.com/stdlib-js/stdlib/commit/d3f384758b05eaf74d6d1ed81c8e4a7712e35c15) - **docs:** add `f_x` example _(by Athan Reines)_
-   [`6f642bf`](https://github.com/stdlib-js/stdlib/commit/6f642bf515e928ca27a5245e1fa021484982c6f9) - **docs:** add `d_x` example _(by Athan Reines)_
-   [`23f4cb5`](https://github.com/stdlib-js/stdlib/commit/23f4cb5d51eef16ca8229560d4d35c4537892c50) - **docs:** add `b_x` example _(by Athan Reines)_
-   [`1e907c0`](https://github.com/stdlib-js/stdlib/commit/1e907c0e9fb203d0b045d04eb1109eb71a49a08e) - **docs:** document C APIs _(by Athan Reines)_
-   [`6e315b0`](https://github.com/stdlib-js/stdlib/commit/6e315b07350876fcd04f83290fad4ac38c757e7b) - **build:** update manifest _(by Athan Reines)_
-   [`08aeae7`](https://github.com/stdlib-js/stdlib/commit/08aeae7804a6c7b95d1b18e2001854bfa5d98a03) - **feat:** add loop implementations _(by Athan Reines)_
-   [`1d26ae4`](https://github.com/stdlib-js/stdlib/commit/1d26ae441913819d1de434fc2dbfacf092cd0df2) - **build:** add loop generation scripts and refactor templates _(by Athan Reines)_
-   [`b71f305`](https://github.com/stdlib-js/stdlib/commit/b71f305ed0f5e7bd763adcc44c710c9f751e1f66) - **feat:** add header files _(by Athan Reines)_
-   [`5f03a9c`](https://github.com/stdlib-js/stdlib/commit/5f03a9c9c4192b27996e9fb22959ca948230396a) - **fix:** update function names and fix buffer dtype _(by Athan Reines)_
-   [`7536870`](https://github.com/stdlib-js/stdlib/commit/75368709f4bdeb91221d08492b5a0bc9c94f5b71) - **docs:** fix example and update docs _(by Athan Reines)_
-   [`f22a9ab`](https://github.com/stdlib-js/stdlib/commit/f22a9ab1c1c50aacc3529b77401469c915f79aaf) - **fix:** ensure support for allocating zero-dimensional ndarrays _(by Athan Reines)_
-   [`6b2c525`](https://github.com/stdlib-js/stdlib/commit/6b2c525c004ce04def43ac37edace672d414916d) - **build:** add manifest file _(by Athan Reines)_
-   [`3677e41`](https://github.com/stdlib-js/stdlib/commit/3677e411f8dad66192e35cc15290e551a5534d4c) - **feat:** add dispatch implementation _(by Athan Reines)_
-   [`2c5c512`](https://github.com/stdlib-js/stdlib/commit/2c5c5127bd8bec569f88086096c65e39efc722c9) - **docs:** update comment _(by Athan Reines)_
-   [`19ed652`](https://github.com/stdlib-js/stdlib/commit/19ed652198d5f219df78a46f8d4d0a5447ab2cb1) - **style:** reorder variable declarations to match ndarray/base/unary _(by Athan Reines)_
-   [`2b67d75`](https://github.com/stdlib-js/stdlib/commit/2b67d75c6c85b360e539bc5316ad0607a08d9521) - **docs:** fix examples and resolve lint error _(by Athan Reines)_
-   [`a934d8c`](https://github.com/stdlib-js/stdlib/commit/a934d8c2b9261053a94f90840c93cea9ea7bfc82) - **build:** add documentation template _(by Athan Reines)_
-   [`5543e2c`](https://github.com/stdlib-js/stdlib/commit/5543e2c370163b6bce15115c6902c4c06d4705ba) - **docs:** document predicate interfaces _(by Athan Reines)_
-   [`15931ac`](https://github.com/stdlib-js/stdlib/commit/15931ac3c7825db6951cad8470e8737618f7f18e) - **chore:** update template to include predicate function signatures _(by Athan Reines)_
-   [`29c95a5`](https://github.com/stdlib-js/stdlib/commit/29c95a5095aa88870e3515b853eef6d6f6b67570) - **build:** add template for source files _(by Athan Reines)_
-   [`461ea5c`](https://github.com/stdlib-js/stdlib/commit/461ea5c11458392ef9310b6ef398b6138ccc3e4d) - **docs:** add README _(by Athan Reines)_
-   [`4846eb1`](https://github.com/stdlib-js/stdlib/commit/4846eb195c29d2133d39717da261b73cbe9eac7c) - **style:** fix spacing _(by Athan Reines)_
-   [`af44236`](https://github.com/stdlib-js/stdlib/commit/af4423684f924575e9bedcb47348ab455b6db688) - **feat:** add main header file _(by Athan Reines)_
-   [`1c01e33`](https://github.com/stdlib-js/stdlib/commit/1c01e334f75f28a39e08b89fab0117add60e3664) - **feat:** add macros header _(by Athan Reines)_
-   [`608f79b`](https://github.com/stdlib-js/stdlib/commit/608f79be4c10e031e8cfb450561ced24eee221e3) - **feat:** add 10d blocked macros _(by Athan Reines)_
-   [`552d565`](https://github.com/stdlib-js/stdlib/commit/552d565db6cf90e962da92793af6ac7f00846bd4) - **feat:** add 5d blocked macros _(by Athan Reines)_
-   [`6f0da38`](https://github.com/stdlib-js/stdlib/commit/6f0da38194edf4a54349071f7b4704fde6059865) - **feat:** add 6d blocked macros _(by Athan Reines)_
-   [`74fe0a2`](https://github.com/stdlib-js/stdlib/commit/74fe0a292a06f08be392bb231b4e28df6c73672d) - **feat:** add 7d blocked macros _(by Athan Reines)_
-   [`03696ac`](https://github.com/stdlib-js/stdlib/commit/03696ac18aff30b250b446017ce04a92aad2e9d1) - **feat:** add 8d blocked macros _(by Athan Reines)_
-   [`3764601`](https://github.com/stdlib-js/stdlib/commit/3764601d1c8ce115e1a068e9ff103d2dc53b1e4e) - **feat:** add 9d blocked macros _(by Athan Reines)_
-   [`26395f5`](https://github.com/stdlib-js/stdlib/commit/26395f59c471187503619bdbd4339297012642b5) - **feat:** add 4d blocked macros _(by Athan Reines)_
-   [`28aa078`](https://github.com/stdlib-js/stdlib/commit/28aa0787076a7f280df934d2fb3350736f8355c0) - **feat:** add 3d blocked macros _(by Athan Reines)_
-   [`b611927`](https://github.com/stdlib-js/stdlib/commit/b6119272bb72f287656606032b38fdea3a89fcfb) - **feat:** add n-d macros _(by Athan Reines)_
-   [`4695983`](https://github.com/stdlib-js/stdlib/commit/4695983369ab642e91c9cbed641bbac291d90bed) - **feat:** add 10d macros _(by Athan Reines)_
-   [`44a361c`](https://github.com/stdlib-js/stdlib/commit/44a361c150864c56d06975a7d27368b49fe51766) - **feat:** add 9d macros _(by Athan Reines)_
-   [`f33e9ce`](https://github.com/stdlib-js/stdlib/commit/f33e9ce577867ade65c8f46049909931f4364663) - **feat:** add 8d macros _(by Athan Reines)_
-   [`835bd41`](https://github.com/stdlib-js/stdlib/commit/835bd415145e4f72c46ec7222a2f90fbcc79b791) - **fix:** remove extra slash _(by Athan Reines)_
-   [`1032827`](https://github.com/stdlib-js/stdlib/commit/1032827c6b8d735e596b586483ced0ab56c65733) - **feat:** add 7d macros _(by Athan Reines)_
-   [`375cc14`](https://github.com/stdlib-js/stdlib/commit/375cc1414897521d2a08cf68431e9d9b57057d51) - **feat:** add 6d macros _(by Athan Reines)_
-   [`ef5ac9c`](https://github.com/stdlib-js/stdlib/commit/ef5ac9c8be208e28126ca44197cf6eaf7022d343) - **feat:** add 5d macros _(by Athan Reines)_
-   [`fb74648`](https://github.com/stdlib-js/stdlib/commit/fb74648f427a15f27765c46130aadb64a432f0b4) - **feat:** add 4d macros _(by Athan Reines)_
-   [`92b4704`](https://github.com/stdlib-js/stdlib/commit/92b47045fe2b3d36a2a1ea802411b2c9bff221f9) - **feat:** add 3d macros _(by Athan Reines)_
-   [`382eff4`](https://github.com/stdlib-js/stdlib/commit/382eff4642422f1e7a8ff0f1fb05b5ec9642384d) - **docs:** fix comment _(by Athan Reines)_
-   [`6126c56`](https://github.com/stdlib-js/stdlib/commit/6126c560ec19909e26ea9182b09e362805dcdad1) - **feat:** add 2d blocked macros _(by Athan Reines)_
-   [`c274741`](https://github.com/stdlib-js/stdlib/commit/c274741b9abb10df5dc8a887ca2500db5bb506c0) - **fix:** define constant pointer _(by Athan Reines)_
-   [`e76a62f`](https://github.com/stdlib-js/stdlib/commit/e76a62fbd4563eaa921bbfe5e4b515ec8a2668bf) - **fix:** set pointer to constant _(by Athan Reines)_
-   [`845e64a`](https://github.com/stdlib-js/stdlib/commit/845e64a2f7e12bd60729097230774569b2d4954e) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3609a6b`](https://github.com/stdlib-js/stdlib/commit/3609a6beacc5cecaad7b9906ee796c4897801892) - **feat:** add 2d macros _(by Athan Reines)_
-   [`30a9f4d`](https://github.com/stdlib-js/stdlib/commit/30a9f4d177d487dd6211707a47a4197a736d24f0) - **feat:** add 1d macros _(by Athan Reines)_
-   [`b4d1f2a`](https://github.com/stdlib-js/stdlib/commit/b4d1f2acb831253107b9e6e4a11bf0660f3c1660) - **chore:** update copyright years _(by Athan Reines)_
-   [`4194f20`](https://github.com/stdlib-js/stdlib/commit/4194f20366c7ad8ae0121a9e5cd1821f8edaaa6f) - **feat:** add header for dispatch function _(by Athan Reines)_
-   [`7e4c3fc`](https://github.com/stdlib-js/stdlib/commit/7e4c3fcc009fa5d2681378249f0de42b0cb67920) - **docs:** add TypeScript declarations _(by Athan Reines)_
-   [`5c412d3`](https://github.com/stdlib-js/stdlib/commit/5c412d3fbf47959a6b7d386fcb319dad664ddbde) - **feat:** add constant macros _(by Athan Reines)_
-   [`f0dc809`](https://github.com/stdlib-js/stdlib/commit/f0dc80912cc1ad7ab94f05a90704e96c75aa69fc) - **feat:** add typedefs _(by Athan Reines)_
-   [`242e3a9`](https://github.com/stdlib-js/stdlib/commit/242e3a9378662d968b32e65e5e15f0c545b79b7d) - **feat:** add dispatch object header _(by Athan Reines)_
-   [`af95422`](https://github.com/stdlib-js/stdlib/commit/af954224f1ff50e950c27f9fb56e7453e6eca4b5) - **docs:** add folder README _(by Athan Reines)_
-   [`de19c22`](https://github.com/stdlib-js/stdlib/commit/de19c2218e00215027ff8f57bcfaae326cf590ee) - **test:** add initial test file _(by Athan Reines)_
-   [`ada26fc`](https://github.com/stdlib-js/stdlib/commit/ada26fc7215bcaef495b16f2db2c7a306d449d42) - **docs:** add package meta data _(by Athan Reines)_
-   [`8f3b1e2`](https://github.com/stdlib-js/stdlib/commit/8f3b1e265eee6bcdd2b822c54e1742fdfd276240) - **docs:** add REPL help _(by Athan Reines)_
-   [`7ca0425`](https://github.com/stdlib-js/stdlib/commit/7ca042590eea8a8d796bfa86e6662810d3176c6b) - **docs:** add example _(by Athan Reines)_
-   [`1b340b4`](https://github.com/stdlib-js/stdlib/commit/1b340b4aba5c597ea2a1cae079264215b62c823c) - **bench:** add benchmarks _(by Athan Reines)_
-   [`090d188`](https://github.com/stdlib-js/stdlib/commit/090d188f6925e3d6cdc98f63815996ef952bf249) - **build:** add header template _(by Athan Reines)_
-   [`9f517d8`](https://github.com/stdlib-js/stdlib/commit/9f517d8d5d18593c7a60d0fb4d0b0fe51f7087d0) - **feat:** add header files for internal C utilities _(by Athan Reines)_
-   [`7a58757`](https://github.com/stdlib-js/stdlib/commit/7a587578700738d61b0beddb311c967a8bf4c0f7) - **feat:** add internal C utilities _(by Athan Reines)_
-   [`4b2a5de`](https://github.com/stdlib-js/stdlib/commit/4b2a5de6d1d42c0ab318f71d77af2ffa1b86b1fc) - **feat:** add implementation for `ndarray/base/every` _(by Athan Reines)_
-   [`843fd22`](https://github.com/stdlib-js/stdlib/commit/843fd22b54dd151a98bf2dd9f145147a6e7f8522) - **docs:** fix example _(by Athan Reines)_
-   [`d6437f7`](https://github.com/stdlib-js/stdlib/commit/d6437f72ff5f7b0b08c531e25826651f28757143) - **docs:** fix example _(by Athan Reines)_
-   [`ea0fc20`](https://github.com/stdlib-js/stdlib/commit/ea0fc20c91111d85cc32c9d38bd7ce7a70b825f8) - **chore:** fix EditorConfig lint error [(#6135)](https://github.com/stdlib-js/stdlib/pull/6135) _(by Bhavishy Agrawal, Athan Reines)_
-   [`b6a6575`](https://github.com/stdlib-js/stdlib/commit/b6a657548d4e7beacc37f26e7f49c77ae3ea2f0b) - **chore:** fix EditorConfig lint errors [(#6057)](https://github.com/stdlib-js/stdlib/pull/6057) _(by Gautam Kaushik)_
-   [`45a92db`](https://github.com/stdlib-js/stdlib/commit/45a92dba41673fda4e01deb4cfc74e7bcb28d50b) - **bench:** fix require expression _(by Athan Reines)_
-   [`3938b26`](https://github.com/stdlib-js/stdlib/commit/3938b265e603116448c89fcaa58df70e79d40f59) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`40b4245`](https://github.com/stdlib-js/stdlib/commit/40b4245a2a2ddc1fc8d93ea54a6f629102a037bc) - **chore:** fix EditorConfig lint errors [(#5970)](https://github.com/stdlib-js/stdlib/pull/5970) _(by Gautam Kaushik)_
-   [`a1e8f03`](https://github.com/stdlib-js/stdlib/commit/a1e8f03af0ee470d0783cb840878dc7cde0826c3) - **chore:** fix EditorConfig lint errors [(#5543)](https://github.com/stdlib-js/stdlib/pull/5543) _(by Ditsu S, Athan Reines, Philipp Burckhardt)_
-   [`2f0aa48`](https://github.com/stdlib-js/stdlib/commit/2f0aa48ef6d561779d4bd4c4a54fe00a5a26c0e1) - **feat:** update namespace TypeScript declarations [(#5436)](https://github.com/stdlib-js/stdlib/pull/5436) _(by stdlib-bot)_
-   [`9d532b5`](https://github.com/stdlib-js/stdlib/commit/9d532b5510055d80c5df8ba4c8e897c1670dcd1a) - **docs:** update namespace table of contents [(#5438)](https://github.com/stdlib-js/stdlib/pull/5438) _(by stdlib-bot, Philipp Burckhardt)_
-   [`c1b6794`](https://github.com/stdlib-js/stdlib/commit/c1b6794e36255d7df6795f5f5f4d3e493165f397) - **feat:** add `isOutputDataTypePolicy` to namespace _(by Athan Reines)_
-   [`9cabe87`](https://github.com/stdlib-js/stdlib/commit/9cabe87a0ce5401967f41d91dc4479a722ba3288) - **feat:** add `ndarray/base/assert/is-output-data-type-policy` _(by Athan Reines)_
-   [`2632915`](https://github.com/stdlib-js/stdlib/commit/2632915e58a2949e11840ce39161f5056a700afc) - **test:** fix variable name _(by Athan Reines)_
-   [`f230249`](https://github.com/stdlib-js/stdlib/commit/f23024908c1d43ff5c2a8402a53cad2ff1054366) - **feat:** add support for `_and_generic` data type policies _(by Athan Reines)_
-   [`c27d672`](https://github.com/stdlib-js/stdlib/commit/c27d672d1d72d49c7331f44b9b00f6324d67f218) - **test:** fix tests due to upstream patches _(by Athan Reines)_
-   [`ba9b416`](https://github.com/stdlib-js/stdlib/commit/ba9b4160f16f1ae1a7f8603920ae0a9f43e6b29f) - **fix:** rename `bool` to `boolean` to match data type kind and avoid conflict with `bool` data type _(by Athan Reines)_
-   [`2b8c0d7`](https://github.com/stdlib-js/stdlib/commit/2b8c0d7579975a2fffdcf8cd8607d93ab8fe5658) - **feat:** add policies which support returning a \"generic\" data type _(by Athan Reines)_
-   [`81e5755`](https://github.com/stdlib-js/stdlib/commit/81e5755a07adae5d75fbbd113f677d57247c94bc) - **refactor:** update path _(by Athan Reines)_
-   [`d38fd36`](https://github.com/stdlib-js/stdlib/commit/d38fd36fcf6ac58240b13abe41ceb3046f36a8b2) - **style:** resolve lint errors _(by Athan Reines)_
-   [`836170d`](https://github.com/stdlib-js/stdlib/commit/836170decec14309639deb41ae3a3c22256d68af) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`421c4cf`](https://github.com/stdlib-js/stdlib/commit/421c4cfcd29b8dafd580ef8feecb1d664de64040) - **bench:** fix assertion _(by Athan Reines)_
-   [`ad5e480`](https://github.com/stdlib-js/stdlib/commit/ad5e480824fd11be76a4ecd064a6f1e1f228162e) - **bench:** fix invocations _(by Athan Reines)_
-   [`30f0e04`](https://github.com/stdlib-js/stdlib/commit/30f0e04aa6bac8f09661925a1975f8e065321a33) - **chore:** resolve lint errors _(by Athan Reines)_
-   [`00b45b2`](https://github.com/stdlib-js/stdlib/commit/00b45b292b95bcaa1b47f4cd3b933c94bbf5f7be) - **docs:** update examples _(by Athan Reines)_
-   [`2e9ea06`](https://github.com/stdlib-js/stdlib/commit/2e9ea0690e40506e0c09764f40f8163fb0c7ff7c) - **fix:** update signatures _(by Athan Reines)_
-   [`f75dcc2`](https://github.com/stdlib-js/stdlib/commit/f75dcc2318bdfb56f5372ea81683a0be2b26b7e9) - **feat:** enable completed macros _(by Athan Reines)_
-   [`390d7df`](https://github.com/stdlib-js/stdlib/commit/390d7df2e67aedbf14b148fa1bafa3963d93a7bf) - **docs:** update examples _(by Athan Reines)_
-   [`59e3ecb`](https://github.com/stdlib-js/stdlib/commit/59e3ecbe6a175a51d5fdf9568c160c07640ded93) - **docs:** update examples _(by Athan Reines)_
-   [`f55d93c`](https://github.com/stdlib-js/stdlib/commit/f55d93c0d2c8ff2fcb27ac1cec1f05648fbaf9e8) - **docs:** update comment _(by Athan Reines)_
-   [`a30acad`](https://github.com/stdlib-js/stdlib/commit/a30acadd3b5501e87434d81a67da469dc669814b) - **docs:** update examples _(by Athan Reines)_
-   [`510faa8`](https://github.com/stdlib-js/stdlib/commit/510faa8105a50136c0515b502538525cbd73a218) - **docs:** update copy _(by Athan Reines)_
-   [`40580e2`](https://github.com/stdlib-js/stdlib/commit/40580e249115744f20e97bc85a8b4168a39596d8) - **build:** add source templates _(by Athan Reines)_
-   [`e0729ac`](https://github.com/stdlib-js/stdlib/commit/e0729ac66ecdc917546e59767d037c33fdaebe63) - **build:** add manifest file _(by Athan Reines)_
-   [`3552e0e`](https://github.com/stdlib-js/stdlib/commit/3552e0e05840ebfc2fe3455384ddc014b447c1ca) - **bench:** add 2d benchmarks _(by Athan Reines)_
-   [`af2bd1f`](https://github.com/stdlib-js/stdlib/commit/af2bd1f4518bb0f599d3b3b4d598dd08829ae97d) - **bench:** add 1d benchmarks _(by Athan Reines)_
-   [`d3e18e1`](https://github.com/stdlib-js/stdlib/commit/d3e18e1a37c524f1e7d7f3f4723cbc63977a9d03) - **bench:** add 11d benchmarks _(by Athan Reines)_
-   [`8420c5a`](https://github.com/stdlib-js/stdlib/commit/8420c5aae35d63025cee62e5c4f8eee30f0b45dd) - **bench:** add 10d benchmarks _(by Athan Reines)_
-   [`0a457b7`](https://github.com/stdlib-js/stdlib/commit/0a457b79efc50fca93946020d071b5f071c100bd) - **build:** add header template _(by Athan Reines)_
-   [`8e40a3c`](https://github.com/stdlib-js/stdlib/commit/8e40a3c3c8bddb453028fa3a3800546657e18b4e) - **build:** add docs template _(by Athan Reines)_
-   [`c645151`](https://github.com/stdlib-js/stdlib/commit/c6451519aad4497373b2ce803467673309f746af) - **chore:** add package meta data _(by Athan Reines)_
-   [`fdbe9c2`](https://github.com/stdlib-js/stdlib/commit/fdbe9c218cfe554e8e929186f4ba4e70ba884c72) - **docs:** add README _(by Athan Reines)_
-   [`9f59d85`](https://github.com/stdlib-js/stdlib/commit/9f59d859b51df15f67ab19ee6b1b52c386c52a8c) - **feat:** add dispatcher _(by Athan Reines)_
-   [`74a1e24`](https://github.com/stdlib-js/stdlib/commit/74a1e244d67128d21fb053d3819c461ba682b804) - **docs:** add example _(by Athan Reines)_
-   [`665d4fe`](https://github.com/stdlib-js/stdlib/commit/665d4fef52207ace1795cbcd226f4eccfd0b54e8) - **feat:** add 3d accumulation macros _(by Athan Reines)_
-   [`c82563a`](https://github.com/stdlib-js/stdlib/commit/c82563aa50c03568da53abce9420b97924f60e3f) - **fix:** remove continuation _(by Athan Reines)_
-   [`05201fc`](https://github.com/stdlib-js/stdlib/commit/05201fc38530d538e5e6a6124d7406a9720e51f5) - **feat:** add macros for 2d accumulation _(by Athan Reines)_
-   [`77ad50a`](https://github.com/stdlib-js/stdlib/commit/77ad50a2c98aefbf161fbbf19c286c966259e72b) - **docs:** rename parameter _(by Athan Reines)_
-   [`82a0d1b`](https://github.com/stdlib-js/stdlib/commit/82a0d1b2e045e08bc4bb5b8eb3c2e3e0c77e5ac1) - **refactor:** rename parameter _(by Athan Reines)_
-   [`52f7ac2`](https://github.com/stdlib-js/stdlib/commit/52f7ac26eff82f57ccfca5a3b04c15dbacad074e) - **fix:** use correct stride _(by Athan Reines)_
-   [`e689326`](https://github.com/stdlib-js/stdlib/commit/e68932672651e213b4cf6500100d7055b794ba82) - **fix:** use correct stride _(by Athan Reines)_
-   [`e3e0b26`](https://github.com/stdlib-js/stdlib/commit/e3e0b26c6cee0ceaef93c85895ad65e3178399db) - **feat:** add header file _(by Athan Reines)_
-   [`4ccc539`](https://github.com/stdlib-js/stdlib/commit/4ccc5395a330137ccb62cfdd9e59035beb79c948) - **feat:** add header file _(by Athan Reines)_
-   [`963a710`](https://github.com/stdlib-js/stdlib/commit/963a7106b0f2b895403ce28a6d384c2f0f80eae6) - **feat:** add header files _(by Athan Reines)_
-   [`629d388`](https://github.com/stdlib-js/stdlib/commit/629d388f7cfee9c1d539c89ab0a401e5496074b2) - **feat:** add headers for internal utilities _(by Athan Reines)_
-   [`be03002`](https://github.com/stdlib-js/stdlib/commit/be030020b7201707258c67b8dc278792dabd2426) - **docs:** add folder README _(by Athan Reines)_
-   [`9055997`](https://github.com/stdlib-js/stdlib/commit/90559976d2b8f3b825ad434dfdae86f8505a876f) - **feat:** add internal utilities _(by Athan Reines)_
-   [`b0fecf0`](https://github.com/stdlib-js/stdlib/commit/b0fecf04e18fe12dccd1faa2b6f3871efa71bb8b) - **test:** add stub test file _(by Athan Reines)_
-   [`efe1f05`](https://github.com/stdlib-js/stdlib/commit/efe1f05049247502e9b124957755ebc6d7974b4e) - **docs:** add note _(by Athan Reines)_
-   [`fc93a7c`](https://github.com/stdlib-js/stdlib/commit/fc93a7c94279c57675c8fc695189200ec0129821) - **docs:** add note _(by Athan Reines)_
-   [`1634973`](https://github.com/stdlib-js/stdlib/commit/16349736f27970606eda37417f4d2c868d9f1457) - **docs:** add note _(by Athan Reines)_
-   [`2d758d2`](https://github.com/stdlib-js/stdlib/commit/2d758d2dbab56194af31b9d54988b5fb9b928860) - **docs:** add note _(by Athan Reines)_
-   [`705dd30`](https://github.com/stdlib-js/stdlib/commit/705dd302fe6448af5addcacf9215574da5473f31) - **docs:** update examples _(by Athan Reines)_
-   [`e661213`](https://github.com/stdlib-js/stdlib/commit/e66121352ef767cdb87d19e938b1eccf7970fa3a) - **feat:** update namespace TypeScript declarations [(#4706)](https://github.com/stdlib-js/stdlib/pull/4706) _(by stdlib-bot)_
-   [`cff470f`](https://github.com/stdlib-js/stdlib/commit/cff470f9608165100c8c122fce70c40b1af864ec) - **docs:** update namespace table of contents (#4708) _(by stdlib-bot, Planeshifter)_
-   [`741b6f1`](https://github.com/stdlib-js/stdlib/commit/741b6f1df8ce11e77fb22c279cee6bbae3323176) - **feat:** add `spreadDimensions` to namespace _(by Athan Reines)_
-   [`3767255`](https://github.com/stdlib-js/stdlib/commit/3767255c7cfe85f09cea5c007e21297cd628245d) - **feat:** add `ndarray/base/spread-dimensions` _(by Athan Reines)_
-   [`712a9a8`](https://github.com/stdlib-js/stdlib/commit/712a9a8554f59fdfe520c4e2daafdbfd93637c76) - **fix:** compute singleton strides as if strides computed apriori _(by Athan Reines)_
-   [`c634089`](https://github.com/stdlib-js/stdlib/commit/c634089f1fdf724c589c016b55da015a1d779709) - **refactor:** use ndarray utility to normalize an index _(by Athan Reines)_
-   [`dbb338e`](https://github.com/stdlib-js/stdlib/commit/dbb338e80336515e9f7ef602188985bbbe9b9010) - **docs:** update related packages sections [(#4690)](https://github.com/stdlib-js/stdlib/pull/4690) _(by stdlib-bot)_
-   [`a94dcea`](https://github.com/stdlib-js/stdlib/commit/a94dceaa9469c774ee4622567e4c15a15e215bcf) - **feat:** add `isColumnMajorString` to namespace _(by Athan Reines)_
-   [`76872c7`](https://github.com/stdlib-js/stdlib/commit/76872c76f1c655afe5e87d9d894be37f6a07c08b) - **feat:** add `ndarray/base/assert/is-column-major-string` _(by Athan Reines)_
-   [`5e1be08`](https://github.com/stdlib-js/stdlib/commit/5e1be08ff661fb981dc4a91c2e9d37d7396327f5) - **feat:** add `isRowMajorString` to namespace _(by Athan Reines)_
-   [`8cce31a`](https://github.com/stdlib-js/stdlib/commit/8cce31aadb16c58d167e89b6b9f8483d9314715f) - **feat:** add `ndarray/base/assert/is-row-major-string` _(by Athan Reines)_
-   [`851a95f`](https://github.com/stdlib-js/stdlib/commit/851a95f2201a21f8a1535f61cd002de260bd2236) - **bench:** simplify value selection _(by Athan Reines)_
-   [`264a2fc`](https://github.com/stdlib-js/stdlib/commit/264a2fce5b1fcfdf53cb27fe16980f5414564baf) - **refactor:** use base array utility _(by Athan Reines)_
-   [`e588900`](https://github.com/stdlib-js/stdlib/commit/e5889000cb438ee4ea7f1ba8c9a2922b71a9c462) - **chore:** fix meta data _(by Athan Reines)_
-   [`11c2592`](https://github.com/stdlib-js/stdlib/commit/11c25926baf0e0c76912c482663b5c3daf4abd1d) - **chore:** fix meta data _(by Athan Reines)_
-   [`838bb5b`](https://github.com/stdlib-js/stdlib/commit/838bb5be71f0e7f5304cc38c7769653df0d03bd1) - **chore:** fix meta data _(by Athan Reines)_
-   [`908239e`](https://github.com/stdlib-js/stdlib/commit/908239e7cc6b4b3e260d0cc1f5aebb9af35d83c6) - **feat:** add `toUniqueNormalizedIndices` to namespace _(by Athan Reines)_
-   [`494a92b`](https://github.com/stdlib-js/stdlib/commit/494a92bf8a9fba830cbffcc7017097fae36dd73b) - **feat:** add `ndarray/base/to-unique-normalized-indices` _(by Athan Reines)_
-   [`14073ce`](https://github.com/stdlib-js/stdlib/commit/14073ce88718e9a4979110bb5390c9e6fd53a322) - **docs:** fix return type _(by Athan Reines)_
-   [`abcceb2`](https://github.com/stdlib-js/stdlib/commit/abcceb2d29719b7f1ac25c9fa8dd7f41992a5553) - **docs:** fix example return value _(by Athan Reines)_
-   [`524e854`](https://github.com/stdlib-js/stdlib/commit/524e854202862d5b37d66470d719fac1270e33c1) - **feat:** add `toNormalizedIndices` to namespace _(by Athan Reines)_
-   [`9f1d586`](https://github.com/stdlib-js/stdlib/commit/9f1d586a2c8d619deb5c6c6334e1c0fadb452075) - **feat:** add `ndarray/base/to-normalized-indices` _(by Athan Reines)_
-   [`5e72ffb`](https://github.com/stdlib-js/stdlib/commit/5e72ffbd59654061d22173d326e9d66dfe4ed0d3) - **refactor:** allow input to be any array-like object of numbers _(by Athan Reines)_
-   [`7bb4167`](https://github.com/stdlib-js/stdlib/commit/7bb4167cb5017f6ab6a1f4018bd1e0b28f57eb44) - **feat:** add `normalizeIndices` to namespace _(by Athan Reines)_
-   [`8615f56`](https://github.com/stdlib-js/stdlib/commit/8615f568459d831a04b78034ec5141567f13d1d9) - **feat:** add `ndarray/base/normalize-indices` _(by Athan Reines)_
-   [`d2d8a05`](https://github.com/stdlib-js/stdlib/commit/d2d8a05f2b3de75e8a1537e8b71b00f32f71c57b) - **docs:** add TypeScript declarations _(by Athan Reines)_
-   [`ad85c44`](https://github.com/stdlib-js/stdlib/commit/ad85c446105fdd4922bc89900e1cccc003e4ddf3) - **docs:** add repl help _(by Athan Reines)_
-   [`a768ca7`](https://github.com/stdlib-js/stdlib/commit/a768ca7e554ff8224b58e7c9ca5abdbd4994bce2) - **docs:** add example _(by Athan Reines)_
-   [`f706f53`](https://github.com/stdlib-js/stdlib/commit/f706f53580a821ca491a314462a09fd7ef72494e) - **chore:** update copyright years _(by Athan Reines)_
-   [`cc6f711`](https://github.com/stdlib-js/stdlib/commit/cc6f7116815dd33f196292a66017b832b6ff0e30) - **feat:** add main entry point _(by Athan Reines)_
-   [`c90c354`](https://github.com/stdlib-js/stdlib/commit/c90c354affab090f1c91ce1401dcf3acf8320fbe) - **feat:** add an n-d accessors accumulator _(by Athan Reines)_
-   [`064a8f9`](https://github.com/stdlib-js/stdlib/commit/064a8f9fdcc19b02659a44db6dd05b3d5b32a7b3) - **feat:** add an n-d accumulator _(by Athan Reines)_
-   [`2d93dfb`](https://github.com/stdlib-js/stdlib/commit/2d93dfbfa7953c84fd9b03bda5df082b59b309e3) - **feat:** add 9d blocked accessors accumulator _(by Athan Reines)_
-   [`fdc3131`](https://github.com/stdlib-js/stdlib/commit/fdc3131072c2b6c0804092cb8df9fc2860e01021) - **feat:** add 9d blocked accumulator _(by Athan Reines)_
-   [`ea6b38c`](https://github.com/stdlib-js/stdlib/commit/ea6b38c252925110fa3240f8c9cab2aac7d4d0f4) - **feat:** add 9d accessors accumulators _(by Athan Reines)_
-   [`3c51978`](https://github.com/stdlib-js/stdlib/commit/3c5197834ef9003436d9a6a2e65827649a28e97d) - **feat:** add 9d accumulator _(by Athan Reines)_
-   [`24c8a3a`](https://github.com/stdlib-js/stdlib/commit/24c8a3a234cc9ba047815f21d4c994bf85989494) - **feat:** add 8d blocked accessors accumulator _(by Athan Reines)_
-   [`e320953`](https://github.com/stdlib-js/stdlib/commit/e32095351dc5560b67c30e4d1e00282279a04edf) - **feat:** add 8d blocked accumulator _(by Athan Reines)_
-   [`a995be8`](https://github.com/stdlib-js/stdlib/commit/a995be8e3cb2c9a80442ed24056abee15a21a4f4) - **feat:** add 8d accessors accumulator _(by Athan Reines)_
-   [`0a6350e`](https://github.com/stdlib-js/stdlib/commit/0a6350e19d048ce3df15fcba526ad4572089e97d) - **feat:** add 8d accumulator _(by Athan Reines)_
-   [`fe22938`](https://github.com/stdlib-js/stdlib/commit/fe2293857a27ba412cd1bfc7f757ec8b7ab78643) - **feat:** add 7d blocked accessors accumulator _(by Athan Reines)_
-   [`1617255`](https://github.com/stdlib-js/stdlib/commit/1617255739ae2282d166b237c38b05f38303c9b4) - **feat:** add 7d blocked accumulator _(by Athan Reines)_
-   [`627699c`](https://github.com/stdlib-js/stdlib/commit/627699ceb1abe555d9fa6320373c239750e82a9c) - **feat:** add 7d accessors accumulator _(by Athan Reines)_
-   [`39f87db`](https://github.com/stdlib-js/stdlib/commit/39f87db060078addf749b53326670548e02eb34b) - **feat:** add 7d accumulator _(by Athan Reines)_
-   [`c02cc5e`](https://github.com/stdlib-js/stdlib/commit/c02cc5ec7f4834b968878c80df04e6cd5390bc6c) - **feat:** add 6d blocked accessors accumulator _(by Athan Reines)_
-   [`79a6c7c`](https://github.com/stdlib-js/stdlib/commit/79a6c7cc87aa714c9b9e900d532cc44906088743) - **feat:** add 6d blocked accumulator _(by Athan Reines)_
-   [`70d0d2a`](https://github.com/stdlib-js/stdlib/commit/70d0d2aa36f0a3d430aaaf37e018c3b54fec7bb1) - **feat:** add 6d accessors accumulator _(by Athan Reines)_
-   [`3e0c232`](https://github.com/stdlib-js/stdlib/commit/3e0c2323b5d09296cda154271dc0a775deb4bb61) - **feat:** add 6d accumulator _(by Athan Reines)_
-   [`42e1358`](https://github.com/stdlib-js/stdlib/commit/42e13587ea8c874482ccd9d054914e7853c868e3) - **feat:** add 5d blocked accessors accumulator _(by Athan Reines)_
-   [`828a6a6`](https://github.com/stdlib-js/stdlib/commit/828a6a659015cd0187b8b85a3a83105d2f50807c) - **feat:** add 5d blocked accumulator _(by Athan Reines)_
-   [`298fb43`](https://github.com/stdlib-js/stdlib/commit/298fb438f7996eaef6ffb9069057b524d17c4a23) - **feat:** add 5d accessors accumulator _(by Athan Reines)_
-   [`9678ff8`](https://github.com/stdlib-js/stdlib/commit/9678ff84f0823d1272b893c7c638d6b014b17523) - **feat:** add 5d accumulator _(by Athan Reines)_
-   [`ace6b17`](https://github.com/stdlib-js/stdlib/commit/ace6b177e8e4ba85b47c6c3fae39540b70609e0c) - **feat:** add 4d blocked accessors accumulator _(by Athan Reines)_
-   [`c686569`](https://github.com/stdlib-js/stdlib/commit/c68656944c4ff05c3cdcd6ff8f084354b207d86a) - **feat:** add 4d blocked accumulator _(by Athan Reines)_
-   [`afe0d98`](https://github.com/stdlib-js/stdlib/commit/afe0d98c95b5ed839049014e161f368d81d6852f) - **feat:** add 4d accessors accumulator _(by Athan Reines)_
-   [`714ab64`](https://github.com/stdlib-js/stdlib/commit/714ab64dcbc8911f317ffc4e3b315b1c48192eb6) - **feat:** add 4d accumulator _(by Athan Reines)_
-   [`062be58`](https://github.com/stdlib-js/stdlib/commit/062be5859727da44f5af9d38cde6de39f61b51f7) - **feat:** add 3d blocked accessors accumulator _(by Athan Reines)_
-   [`a78f2b1`](https://github.com/stdlib-js/stdlib/commit/a78f2b162c32840702e0b02e8d730ae1b568ae97) - **feat:** add 3d blocked accumulator _(by Athan Reines)_
-   [`ea33936`](https://github.com/stdlib-js/stdlib/commit/ea339369e379fd22a635e1e11c7e9412a4385528) - **feat:** add 3d accessors accumulator _(by Athan Reines)_
-   [`33036b0`](https://github.com/stdlib-js/stdlib/commit/33036b038cecaa5b98e1b4793d41077cc9168513) - **feat:** add 3d accumulator _(by Athan Reines)_
-   [`45fe885`](https://github.com/stdlib-js/stdlib/commit/45fe885cc5f595cf68804bf605f5dc4fdc5a3580) - **feat:** add 2d blocked accessors accumulator _(by Athan Reines)_
-   [`4c080fd`](https://github.com/stdlib-js/stdlib/commit/4c080fd599fdff49cade83dbd29d6b75f862c7bb) - **feat:** add 2d blocked accumulator _(by Athan Reines)_
-   [`35ef28d`](https://github.com/stdlib-js/stdlib/commit/35ef28d935caeb85d7369cfe0e8b984abb61ef8b) - **docs:** fix comment _(by Athan Reines)_
-   [`48e9197`](https://github.com/stdlib-js/stdlib/commit/48e919759ec6c48d3c3f328014af204ee81c0981) - **docs:** fix comment _(by Athan Reines)_
-   [`caf7397`](https://github.com/stdlib-js/stdlib/commit/caf7397f94553933295586c183275201e7df96e7) - **feat:** add 2d accessors accumulator _(by Athan Reines)_
-   [`1a5172d`](https://github.com/stdlib-js/stdlib/commit/1a5172d9de881e97d4300b022201a154eb1e0ca0) - **feat:** add 2d accumulator _(by Athan Reines)_
-   [`74d9fef`](https://github.com/stdlib-js/stdlib/commit/74d9fefaff44947b314862a3574857e0cdb7ab03) - **feat:** add 1d accessors accumulator _(by Athan Reines)_
-   [`2d97fb5`](https://github.com/stdlib-js/stdlib/commit/2d97fb548f0d0c7722bc1d4c540b352b203ff236) - **feat:** add 1d accumulator _(by Athan Reines)_
-   [`db61fca`](https://github.com/stdlib-js/stdlib/commit/db61fcae67ae7bb23ac2b9ce0084eb1f67b18cf6) - **feat:** add 10d blocked accessor accumulator _(by Athan Reines)_
-   [`8bc84b3`](https://github.com/stdlib-js/stdlib/commit/8bc84b33f635d90af7c2da209bcf6fb4fce0e15f) - **feat:** add 10d blocked accumulator _(by Athan Reines)_
-   [`b516586`](https://github.com/stdlib-js/stdlib/commit/b51658624b80eb39eddeb5d752b781f77a2c3b5a) - **feat:** add 10d accessors accumulator _(by Athan Reines)_
-   [`f36a0ab`](https://github.com/stdlib-js/stdlib/commit/f36a0ab4aaa1cdf08748fcde1339fe41b335eca2) - **feat:** add 10d accumulator _(by Athan Reines)_
-   [`7601be7`](https://github.com/stdlib-js/stdlib/commit/7601be773588756a38c537b4dbc48f1ae4d2c90a) - **feat:** add 0d accessor accumulator _(by Athan Reines)_
-   [`a049375`](https://github.com/stdlib-js/stdlib/commit/a04937599dfcc1cb4dbd1c3998748f8fd72e7610) - **feat:** add 0d accumulator _(by Athan Reines)_
-   [`e0af8c4`](https://github.com/stdlib-js/stdlib/commit/e0af8c4bf522a77f3c0073acbb0b1a0679575809) - **docs:** fix description _(by Athan Reines)_
-   [`10a14b5`](https://github.com/stdlib-js/stdlib/commit/10a14b576aa39aba24959261860788f82efdcd26) - **docs:** fix description _(by Athan Reines)_
-   [`9f49cfb`](https://github.com/stdlib-js/stdlib/commit/9f49cfb0e8047348ee5dc24d64bf82afbc7ca644) - **docs:** fix description _(by Athan Reines)_
-   [`769b921`](https://github.com/stdlib-js/stdlib/commit/769b921be1ac5285f0becdaaae27cace376ee124) - **docs:** update related packages sections [(#4638)](https://github.com/stdlib-js/stdlib/pull/4638) _(by stdlib-bot, Athan Reines)_
-   [`cc71dc2`](https://github.com/stdlib-js/stdlib/commit/cc71dc23c9335d7187844e6a020cff2594679e76) - **docs:** update related packages sections [(#4622)](https://github.com/stdlib-js/stdlib/pull/4622) _(by stdlib-bot)_
-   [`f231799`](https://github.com/stdlib-js/stdlib/commit/f231799e1d40cfff7ceb79a6074166a08c4ba072) - **docs:** update related packages sections [(#4545)](https://github.com/stdlib-js/stdlib/pull/4545) _(by stdlib-bot)_
-   [`84a3698`](https://github.com/stdlib-js/stdlib/commit/84a36981e85104c9ee4204a87d3d7b14f4141396) - **docs:** fix grammar _(by Athan Reines)_
-   [`2764a32`](https://github.com/stdlib-js/stdlib/commit/2764a32b5942d2aff2d0fe8cfcb2cd6b9c184633) - **docs:** fix grammar _(by Athan Reines)_
-   [`5e977ba`](https://github.com/stdlib-js/stdlib/commit/5e977ba129f9aa3e1d88ccba7db34a38f355f113) - **docs:** fix grammar and type annotation _(by Athan Reines)_
-   [`f8777ec`](https://github.com/stdlib-js/stdlib/commit/f8777ec116247e8481a20c0798dccfa90baa6171) - **docs:** fix grammar _(by Athan Reines)_
-   [`2bde288`](https://github.com/stdlib-js/stdlib/commit/2bde288643491a4c317a02fe6b835c81e05e2235) - **docs:** fix grammar _(by Athan Reines)_
-   [`4b4fbbe`](https://github.com/stdlib-js/stdlib/commit/4b4fbbe10e081052684191d56965c57cc8f2785b) - **docs:** fix copy and dtype _(by Athan Reines)_
-   [`8a15baa`](https://github.com/stdlib-js/stdlib/commit/8a15baa639e8c4f45479821cf7331715e0546e86) - **docs:** update related packages sections [(#4425)](https://github.com/stdlib-js/stdlib/pull/4425) _(by stdlib-bot)_
-   [`33b46cb`](https://github.com/stdlib-js/stdlib/commit/33b46cbab14e25a72a7464d6d923f09a56ee0d44) - **feat:** update namespace TypeScript declarations [(#4426)](https://github.com/stdlib-js/stdlib/pull/4426) _(by stdlib-bot, Philipp Burckhardt)_
-   [`edae311`](https://github.com/stdlib-js/stdlib/commit/edae3110b4b7cc1d675d44e211ffffcff77d6153) - **docs:** update namespace table of contents [(#4428)](https://github.com/stdlib-js/stdlib/pull/4428) _(by stdlib-bot, Philipp Burckhardt)_
-   [`e4a53d5`](https://github.com/stdlib-js/stdlib/commit/e4a53d5816f5918f7c7fc5135dce21d676835eca) - **docs:** update related packages sections [(#4399)](https://github.com/stdlib-js/stdlib/pull/4399) _(by stdlib-bot)_
-   [`259b682`](https://github.com/stdlib-js/stdlib/commit/259b682b2fb67d03e2987ca02b57d0cbc631ae8e) - **feat:** add support for specifying an array index cache and add support for linear indexing _(by Athan Reines)_
-   [`1ddeba9`](https://github.com/stdlib-js/stdlib/commit/1ddeba98295bb53fb8098d1016f0de4b7f544e96) - **feat:** add `scalar2ndarrayLike` to namespace _(by Athan Reines)_
-   [`b2dcaa0`](https://github.com/stdlib-js/stdlib/commit/b2dcaa0d97eeb11585ab4cae5b7c319308e6b3c2) - **feat:** add `ndarray/base/from-scalar-like` _(by Athan Reines)_
-   [`4301694`](https://github.com/stdlib-js/stdlib/commit/43016945387e02d6396d33cb7134c62c977b7fd8) - **docs:** update related packages sections [(#4362)](https://github.com/stdlib-js/stdlib/pull/4362) _(by stdlib-bot)_
-   [`cdf5e79`](https://github.com/stdlib-js/stdlib/commit/cdf5e79d125ce5da53cfa18df6ffbe2df5fe4d9f) - **docs:** update namespace table of contents [(#4365)](https://github.com/stdlib-js/stdlib/pull/4365) _(by stdlib-bot)_
-   [`25d8240`](https://github.com/stdlib-js/stdlib/commit/25d8240f51b27bd0ee85ca3ef70c89fd3778b902) - **feat:** update namespace TypeScript declarations [(#4363)](https://github.com/stdlib-js/stdlib/pull/4363) _(by stdlib-bot)_
-   [`7dc5c14`](https://github.com/stdlib-js/stdlib/commit/7dc5c14b995c7c4bd286087d04a20497057c0e71) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`44547ea`](https://github.com/stdlib-js/stdlib/commit/44547ead986e505d5fdffac47d44cd1d18480f8c) - **feat:** add `ndarray2fancy` to namespace _(by Athan Reines)_
-   [`3f35e51`](https://github.com/stdlib-js/stdlib/commit/3f35e518a65e0cce1a8bcaf0ef6e4d45c08afc59) - **feat:** add `forEach` to namespace _(by Athan Reines)_
-   [`413827b`](https://github.com/stdlib-js/stdlib/commit/413827b397945f584daa5b2b2380e36d2d833ac3) - **feat:** add `ndindex` to namespace _(by Athan Reines)_
-   [`4d1bbcd`](https://github.com/stdlib-js/stdlib/commit/4d1bbcd8bb4bc13bb77f7fcda7d7701ebadf765d) - **feat:** add types for static methods _(by Athan Reines)_
-   [`0c85b4d`](https://github.com/stdlib-js/stdlib/commit/0c85b4d64aed91d8119330dd7aaa27fbc3629413) - **feat:** add `ndarray/index` _(by Athan Reines)_
-   [`5e2bbef`](https://github.com/stdlib-js/stdlib/commit/5e2bbef14efd5937e23047c01af0e740e6cbd4f6) - **fix:** add missing boolean array support _(by Athan Reines)_
-   [`be3e0b9`](https://github.com/stdlib-js/stdlib/commit/be3e0b984eb981caa758172dc7179cbd6a118a2e) - **fix:** treat generic accessor arrays similar to built-in generic arrays _(by Athan Reines)_
-   [`8f2808d`](https://github.com/stdlib-js/stdlib/commit/8f2808dec8c8a6508841e86453fba823823efc6c) - **docs:** update related packages sections [(#4302)](https://github.com/stdlib-js/stdlib/pull/4302) _(by stdlib-bot)_
-   [`4a70790`](https://github.com/stdlib-js/stdlib/commit/4a707903dfef7c2b56216000165706497d19a251) - **style:** add missing spaces _(by Philipp Burckhardt)_
-   [`acb12c7`](https://github.com/stdlib-js/stdlib/commit/acb12c77fd8eca09956f62e052f79ce1a0d9c1d0) - **refactor:** improve type specificity for array provided to callback _(by Athan Reines)_
-   [`5b71452`](https://github.com/stdlib-js/stdlib/commit/5b71452bd40811341a2e4eaab018c3cc17c5feac) - **docs:** update related packages sections [(#4135)](https://github.com/stdlib-js/stdlib/pull/4135) _(by stdlib-bot, Athan Reines)_
-   [`ac735b1`](https://github.com/stdlib-js/stdlib/commit/ac735b1ee32aa14c3760551c3f9a4acf3843fd76) - **feat:** add `ndarray/for-each` [(#3926)](https://github.com/stdlib-js/stdlib/pull/3926) _(by Muhammad Haris, Athan Reines)_
-   [`8684eb4`](https://github.com/stdlib-js/stdlib/commit/8684eb429498a239bff9bdd72f443dd1cd981552) - **docs:** update related packages sections [(#4114)](https://github.com/stdlib-js/stdlib/pull/4114) _(by stdlib-bot, Athan Reines)_
-   [`c322b66`](https://github.com/stdlib-js/stdlib/commit/c322b6647751b73a9d0fe12bf5665e8e2243d4ca) - **docs:** update related packages sections [(#4070)](https://github.com/stdlib-js/stdlib/pull/4070) _(by stdlib-bot, Philipp Burckhardt)_
-   [`a1b543a`](https://github.com/stdlib-js/stdlib/commit/a1b543a2a1bdf4d1fb9438bd4a13cb971af62063) - **docs:** update related packages sections [(#4009)](https://github.com/stdlib-js/stdlib/pull/4009) _(by stdlib-bot, Philipp Burckhardt)_
-   [`323e4e5`](https://github.com/stdlib-js/stdlib/commit/323e4e5e0f1af8130e8a6462abf619999c955f88) - **feat:** update namespace TypeScript declarations [(#3977)](https://github.com/stdlib-js/stdlib/pull/3977) _(by stdlib-bot, Philipp Burckhardt)_
-   [`c5a9ae2`](https://github.com/stdlib-js/stdlib/commit/c5a9ae2f9d4076665eba406ab1d420ba9df1fbdc) - **docs:** update namespace table of contents [(#3979)](https://github.com/stdlib-js/stdlib/pull/3979) _(by stdlib-bot, Philipp Burckhardt)_
-   [`9d912a3`](https://github.com/stdlib-js/stdlib/commit/9d912a3e992cb9c5fe272a3aecc55293efbc0647) - **feat:** add `ndarray2json` to namespace _(by Athan Reines)_
-   [`ae80da2`](https://github.com/stdlib-js/stdlib/commit/ae80da29fdbfd1be7541df6607715b77b06f1019) - **feat:** add `ndarray/to-json` _(by Athan Reines)_
-   [`aea44c9`](https://github.com/stdlib-js/stdlib/commit/aea44c9c8699a4d748c0db70d4a60801bfc03c40) - **fix:** update loop limit _(by Athan Reines)_
-   [`58e795d`](https://github.com/stdlib-js/stdlib/commit/58e795db467b7bd1d3dc6c5847f91a97fed2ccff) - **feat:** update namespace TypeScript declarations [(#3937)](https://github.com/stdlib-js/stdlib/pull/3937) _(by stdlib-bot, Philipp Burckhardt)_
-   [`c106b69`](https://github.com/stdlib-js/stdlib/commit/c106b69cc141efc8c32e79d55ad8acf07f3c9c0a) - **docs:** update namespace table of contents [(#3939)](https://github.com/stdlib-js/stdlib/pull/3939) _(by stdlib-bot, Philipp Burckhardt)_
-   [`58f02bf`](https://github.com/stdlib-js/stdlib/commit/58f02bf605d6879cd80152f11f913451df2ad494) - **docs:** fix comment _(by Athan Reines)_
-   [`baffefb`](https://github.com/stdlib-js/stdlib/commit/baffefb25177147fa3bafa5c1d0562a7528d5054) - **docs:** fix comment _(by Athan Reines)_
-   [`0546f39`](https://github.com/stdlib-js/stdlib/commit/0546f395abecb502fd703aa364e758bd733cd18e) - **docs:** disable lint rule _(by Athan Reines)_
-   [`5079aa3`](https://github.com/stdlib-js/stdlib/commit/5079aa30f3aa11908c78aac6750b4272852dbb4d) - **docs:** disable lint rule _(by Athan Reines)_
-   [`e81185b`](https://github.com/stdlib-js/stdlib/commit/e81185b4a0fa3537ab4a8a16644b7fa90bb184a3) - **refactor:** rely on `ndarray/to-fancy` for implementation logic _(by Athan Reines)_
-   [`fb1ca76`](https://github.com/stdlib-js/stdlib/commit/fb1ca76ccf2f324c45b24411aa3fd1088a7a7b6e) - **feat:** add `ndarray/to-fancy` _(by Athan Reines)_
-   [`1a202e3`](https://github.com/stdlib-js/stdlib/commit/1a202e3605b10cd01bf9654f8356c72c5c8a8186) - **feat:** update namespace TypeScript declarations [(#3916)](https://github.com/stdlib-js/stdlib/pull/3916) _(by stdlib-bot, Philipp Burckhardt)_
-   [`ef82c21`](https://github.com/stdlib-js/stdlib/commit/ef82c2133cc2cb955eb1fc73da0209eda97de59a) - **docs:** update namespace table of contents [(#3918)](https://github.com/stdlib-js/stdlib/pull/3918) _(by stdlib-bot, Philipp Burckhardt)_
-   [`14427c7`](https://github.com/stdlib-js/stdlib/commit/14427c79bc62f82b16cbadc9d34749901e48d105) - **feat:** add `fill`, `map`, and `toReversed` to namespace _(by Athan Reines)_
-   [`a0d6619`](https://github.com/stdlib-js/stdlib/commit/a0d66193409576538d0f16aa89cbaeedec7898be) - **feat:** add `minSignedIntegerDataType` and `minUnsignedIntegerDataType` to namespace _(by Athan Reines)_
-   [`97e8c1a`](https://github.com/stdlib-js/stdlib/commit/97e8c1aff4f7c1a3b0946d15354a926d82e2120a) - **feat:** add `ndarray/base/min-unsigned-integer-dtype` _(by Athan Reines)_
-   [`c3bffe5`](https://github.com/stdlib-js/stdlib/commit/c3bffe513318480e2ce4645bb05895df8148ee1e) - **feat:** add `ndarray/base/min-signed-integer-dtype` _(by Athan Reines)_
-   [`0d6bf75`](https://github.com/stdlib-js/stdlib/commit/0d6bf755cd3fcefbdf4751bc1f8e011bedefc057) - **refactor:** resolve error constructor and add todos _(by Athan Reines)_
-   [`dbfd8f5`](https://github.com/stdlib-js/stdlib/commit/dbfd8f5c81d11be2142ebfc4f2f0bb0316ba7478) - **feat:** add `filterMap` to namespace _(by Athan Reines)_
-   [`6ff153f`](https://github.com/stdlib-js/stdlib/commit/6ff153f9023cffac527b3243489e6413e989e940) - **feat:** add `ndarray/filter-map` _(by Athan Reines)_
-   [`8d1be60`](https://github.com/stdlib-js/stdlib/commit/8d1be60be03dae4a293d0a2967ab2539d759a498) - **refactor:** remove unnecessary variable _(by Athan Reines)_
-   [`07c9202`](https://github.com/stdlib-js/stdlib/commit/07c92021666d2b439a239397d54a43e5785b3360) - **refactor:** remove unnecessary variable _(by Athan Reines)_
-   [`4cc1f54`](https://github.com/stdlib-js/stdlib/commit/4cc1f54e1c601aefcf00bfa03948f2909eba60be) - **docs:** update example _(by Athan Reines)_
-   [`3cd740e`](https://github.com/stdlib-js/stdlib/commit/3cd740ed3e550ee7411139fef930a96216cff5d9) - **docs:** add example _(by Athan Reines)_
-   [`855b8c2`](https://github.com/stdlib-js/stdlib/commit/855b8c255abba003e9505aa3a80105a2e2b6b3a7) - **docs:** add example _(by Athan Reines)_
-   [`47d03ca`](https://github.com/stdlib-js/stdlib/commit/47d03ca557edea6a39c8fa3cc3262ad85d04cd56) - **docs:** add example _(by Athan Reines)_
-   [`cbc4d3f`](https://github.com/stdlib-js/stdlib/commit/cbc4d3f7514b7213cad4f9d2ca5d916e13eeffa5) - **feat:** add `reject` to namespace _(by Athan Reines)_
-   [`43ccbfb`](https://github.com/stdlib-js/stdlib/commit/43ccbfbf9cd0ffcdd92fbe6ae0cc60db4f46ea6e) - **feat:** add `ndarray/reject` _(by Athan Reines)_
-   [`1cc3e09`](https://github.com/stdlib-js/stdlib/commit/1cc3e095080947f8fdd61ea2217f9b3031b9f93b) - **docs:** fix annotation _(by Athan Reines)_
-   [`7efc6f3`](https://github.com/stdlib-js/stdlib/commit/7efc6f3c8f899974f7d11cb9e06f65f90d5caaa9) - **bench:** fix symbol name _(by Athan Reines)_
-   [`17430f4`](https://github.com/stdlib-js/stdlib/commit/17430f4a7f15da00c9288b2b4d0577b6b7f8007f) - **docs:** add note _(by Athan Reines)_
-   [`354a147`](https://github.com/stdlib-js/stdlib/commit/354a1472bd69ab26c020aa7ba1df043c88e985b2) - **docs:** add note _(by Athan Reines)_
-   [`80542fd`](https://github.com/stdlib-js/stdlib/commit/80542fd459075dc2c49f6e529a21bd661129899e) - **docs:** remove note _(by Athan Reines)_
-   [`831de1b`](https://github.com/stdlib-js/stdlib/commit/831de1b4ba21cda245c073a5412bf1a2e9d7598d) - **feat:** add `map` and `filter` to namespace _(by Athan Reines)_
-   [`d481f26`](https://github.com/stdlib-js/stdlib/commit/d481f264f68deee3497bf73480c2c88efc3a725f) - **feat:** add `ndarray/filter` _(by Athan Reines)_
-   [`082a45a`](https://github.com/stdlib-js/stdlib/commit/082a45a9540b2af89f8cb3bc0b11e56b14e3ff8c) - **style:** fix missing empty line _(by Athan Reines)_
-   [`849c335`](https://github.com/stdlib-js/stdlib/commit/849c33579ea43f853fee93368431275d5481140a) - **docs:** fix description _(by Athan Reines)_
-   [`b4502fb`](https://github.com/stdlib-js/stdlib/commit/b4502fbc4da03910f86c66e68b53e93e99e3e933) - **fix:** remove perf logic in order to ensure expected indices in callback _(by Athan Reines)_
-   [`59814ef`](https://github.com/stdlib-js/stdlib/commit/59814ef8589df3b9792a05f4ca46dcb92c9782e4) - **test:** add argument tests _(by Athan Reines)_
-   [`2825b42`](https://github.com/stdlib-js/stdlib/commit/2825b42e8cd7483d15dfed1c6b389bfcb86d7ca0) - **docs:** update related packages sections [(#3898)](https://github.com/stdlib-js/stdlib/pull/3898) _(by stdlib-bot)_
-   [`a299630`](https://github.com/stdlib-js/stdlib/commit/a299630d08a49ba51c6e3501fbd7d215338ca23a) - **fix:** avoid potential external mutation _(by Athan Reines)_
-   [`2d9de13`](https://github.com/stdlib-js/stdlib/commit/2d9de13da6f54c36452274c5179e1354c7be3f34) - **docs:** fix description _(by Athan Reines)_
-   [`3ea906b`](https://github.com/stdlib-js/stdlib/commit/3ea906bb64f93b4d323bc91f99a176d2729a2cc9) - **feat:** add `ndarray/map` [(#3314)](https://github.com/stdlib-js/stdlib/pull/3314) _(by Muhammad Haris, Athan Reines)_
-   [`cf7d38a`](https://github.com/stdlib-js/stdlib/commit/cf7d38ae3e7bce92cf47778f7b1c3da731121d77) - **docs:** update related packages sections [(#3527)](https://github.com/stdlib-js/stdlib/pull/3527) _(by stdlib-bot)_
-   [`bf5643f`](https://github.com/stdlib-js/stdlib/commit/bf5643fb1a3f32a60903d8e210f71571e609119f) - **docs:** update related packages sections [(#3404)](https://github.com/stdlib-js/stdlib/pull/3404) _(by stdlib-bot)_
-   [`a80835b`](https://github.com/stdlib-js/stdlib/commit/a80835b8f9959a15751adfce5572bb2b29cfeeed) - **refactor:** declare parameters and pointer as const _(by Philipp Burckhardt)_
-   [`6c020d3`](https://github.com/stdlib-js/stdlib/commit/6c020d33665c4aec232196fd86214b296ddc7d36) - **chore:** use relative paths to load package.json file _(by Philipp Burckhardt)_
-   [`b6a2b0b`](https://github.com/stdlib-js/stdlib/commit/b6a2b0b27dc8cc1e9fc02d9679a3ce468cf49b9d) - **docs:** update namespace table of contents [(#3192)](https://github.com/stdlib-js/stdlib/pull/3192) _(by stdlib-bot, Philipp Burckhardt)_
-   [`8b1548f`](https://github.com/stdlib-js/stdlib/commit/8b1548fb45c1ff131f5edac20cb984344a2d28ec) - **feat:** update namespace TypeScript declarations [(#3190)](https://github.com/stdlib-js/stdlib/pull/3190) _(by stdlib-bot, Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 47 people contributed to this release. Thank you to the following contributors:

-   Aryan kumar
-   Athan Reines
-   Bhargav Dabhade
-   Bhavishy Agrawal
-   Bhupesh Kumar
-   Deepak Singh
-   Devshree Bhati
-   Dipjyoti Das
-   Ditsu S
-   DivitJain26
-   Gautam Kaushik
-   Geo Daoyu
-   Guneet Gill
-   Gururaj Gurram
-   Harshit Verma
-   Karan Anand
-   Karan Vasudevamurthy
-   Kate Suraev
-   Loay Ahmed
-   Lokesh Ranjan
-   MANI
-   Matt Van Horn
-   Muhammad Haris
-   Muhammad Taaha Tariq
-   Navyansh Kesarwani
-   Neeraj Pathak
-   Nightt
-   Partha Das
-   Payal Goswami
-   Philipp Burckhardt
-   Piyush Goel
-   Pravesh Kunwar
-   Rohit R Bhat
-   Sagar Ratna Chaudhary
-   Sai Avinash
-   Shivam Thakur
-   Shreelaxmi Hegde
-   Shubham
-   Suyash Pathak
-   Tejasvini Ramaswamy
-   Tushar Bhardwaj
-   Uday Kakade
-   anee3
-   ashutoshsao
-   kaushal-kumar-it
-   lohithganni
-   가은 정

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.3">

## 0.3.3 (2024-11-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.3.2">

## 0.3.2 (2024-11-05)

<section class="features">

### Features

-   [`98e4809`](https://github.com/stdlib-js/stdlib/commit/98e480997058c3f21d3016b97d25f4c4e62231b9) - add `isBooleanDataType` to namespace
-   [`3e7f2ca`](https://github.com/stdlib-js/stdlib/commit/3e7f2ca3c987040575b732129281c384c453e0b8) - add `hasEqualShape` to namespace
-   [`6e74647`](https://github.com/stdlib-js/stdlib/commit/6e74647839e3ca184dd7df80df9bd0ede9505469) - add `ndarray/base/assert/has-equal-shape`
-   [`6a6bc1d`](https://github.com/stdlib-js/stdlib/commit/6a6bc1da925c3c3f24463cf0d381d0d38e84868b) - add `ndarray/base/fill` [(#2817)](https://github.com/stdlib-js/stdlib/pull/2817)
-   [`8bcb738`](https://github.com/stdlib-js/stdlib/commit/8bcb738f0fc355eae92b40541cc61550fda1fbef) - add `ndarray/base/to-reversed` [(#2861)](https://github.com/stdlib-js/stdlib/pull/2861)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`7f368f6`](https://github.com/stdlib-js/stdlib/commit/7f368f6c3f4cea444a304a62616cea36a5f143eb) - remove unused imports from TS declaration file

</section>

<!-- /.bug-fixes -->

<section class="commits">

### Commits

<details>

-   [`99cca3d`](https://github.com/stdlib-js/stdlib/commit/99cca3dc8a07ef39b9821468b8a0f7a4d6cacf72) - **chore:** declare parameter as const array _(by Philipp Burckhardt)_
-   [`2c4e5d8`](https://github.com/stdlib-js/stdlib/commit/2c4e5d824e0c5dc8fd536bf79ff565cee100ce46) - **build:** disable additional lint rule in TS tests _(by Philipp Burckhardt)_
-   [`abf0407`](https://github.com/stdlib-js/stdlib/commit/abf040787f6598438b0100a729a8331b7f80f62f) - **chore:** resolve lint errors in TS files _(by Philipp Burckhardt)_
-   [`7f368f6`](https://github.com/stdlib-js/stdlib/commit/7f368f6c3f4cea444a304a62616cea36a5f143eb) - **fix:** remove unused imports from TS declaration file _(by Philipp Burckhardt)_
-   [`975147f`](https://github.com/stdlib-js/stdlib/commit/975147f3125c786ec1672acb3d2564ca16eaa790) - **docs:** fix TSDoc lint errors _(by Philipp Burckhardt)_
-   [`8f72b43`](https://github.com/stdlib-js/stdlib/commit/8f72b432c0fc81a78641d5689722ecc9671c6f02) - **style:** add missing spaces around parentheses _(by Philipp Burckhardt)_
-   [`37ef5f4`](https://github.com/stdlib-js/stdlib/commit/37ef5f4f43d4fe03643b693a40b166420cbb07fd) - **refactor:** use dedicated array utility _(by Athan Reines)_
-   [`2e00b1f`](https://github.com/stdlib-js/stdlib/commit/2e00b1f79b968e3436fbb2cf406b308029cd7156) - **refactor:** use dedicated array utility _(by Athan Reines)_
-   [`bcc9d29`](https://github.com/stdlib-js/stdlib/commit/bcc9d29f11ad54bd388625ae257668304d829a5c) - **refactor:** use dedicated array utility _(by Athan Reines)_
-   [`8436f67`](https://github.com/stdlib-js/stdlib/commit/8436f675a80d4824d8571b2b1ce91c5c17e3938d) - **refactor:** use dedicated array utility _(by Athan Reines)_
-   [`b675172`](https://github.com/stdlib-js/stdlib/commit/b675172498c9449ca0e957f4af9694b8bc0f8dc6) - **refactor:** use dedicated array utility _(by Athan Reines)_
-   [`6e9f42e`](https://github.com/stdlib-js/stdlib/commit/6e9f42e4c912485d9896eaa16c88b70fd3688e97) - **docs:** harmonize list formatting in repl.txt and ensure starting newline _(by Philipp Burckhardt)_
-   [`f387603`](https://github.com/stdlib-js/stdlib/commit/f387603e739f88a38af3263ce6ff675ad903ee8c) - **docs:** consistently use declarative instead of imperative sentences outside of intros _(by Philipp Burckhardt)_
-   [`95ef049`](https://github.com/stdlib-js/stdlib/commit/95ef04997f2f0f98406dbdf59c5c0ff757c5637a) - **docs:** fix grammar _(by Athan Reines)_
-   [`037a7a8`](https://github.com/stdlib-js/stdlib/commit/037a7a81819bbbf2c0d784678b42d423f47d62ce) - **refactor:** use `const` qualifier and update examples _(by Athan Reines)_
-   [`00651e7`](https://github.com/stdlib-js/stdlib/commit/00651e7847283dadfb29ef6c90addd78380a3c5b) - **refactor:** use `const` qualifier and update examples _(by Athan Reines)_
-   [`114f651`](https://github.com/stdlib-js/stdlib/commit/114f651d1f29cc711adf2990a10d56470650af48) - **refactor:** use base array assertion utility _(by Athan Reines)_
-   [`98e4809`](https://github.com/stdlib-js/stdlib/commit/98e480997058c3f21d3016b97d25f4c4e62231b9) - **feat:** add `isBooleanDataType` to namespace _(by Athan Reines)_
-   [`3e7f2ca`](https://github.com/stdlib-js/stdlib/commit/3e7f2ca3c987040575b732129281c384c453e0b8) - **feat:** add `hasEqualShape` to namespace _(by Athan Reines)_
-   [`6e74647`](https://github.com/stdlib-js/stdlib/commit/6e74647839e3ca184dd7df80df9bd0ede9505469) - **feat:** add `ndarray/base/assert/has-equal-shape` _(by Athan Reines)_
-   [`5debe82`](https://github.com/stdlib-js/stdlib/commit/5debe8216a1449be68fad01af52d896e63163191) - **test:** add tests to `ndarray/base/map` [(#2810)](https://github.com/stdlib-js/stdlib/pull/2810) _(by Muhammad Haris, Athan Reines)_
-   [`0c5f1bc`](https://github.com/stdlib-js/stdlib/commit/0c5f1bc12678832bf4aafddbf2a960e98612327b) - **chore:** rename folder from benchmarks to benchmark _(by Philipp Burckhardt)_
-   [`6a6bc1d`](https://github.com/stdlib-js/stdlib/commit/6a6bc1da925c3c3f24463cf0d381d0d38e84868b) - **feat:** add `ndarray/base/fill` [(#2817)](https://github.com/stdlib-js/stdlib/pull/2817) _(by Muhammad Haris, Athan Reines)_
-   [`8bcb738`](https://github.com/stdlib-js/stdlib/commit/8bcb738f0fc355eae92b40541cc61550fda1fbef) - **feat:** add `ndarray/base/to-reversed` [(#2861)](https://github.com/stdlib-js/stdlib/pull/2861) _(by Muhammad Haris, Athan Reines)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 3 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Muhammad Haris
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.1">

## 0.3.1 (2024-08-18)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.3.0">

## 0.3.0 (2024-08-17)

<section class="features">

### Features

-   [`ba0c5d0`](https://github.com/stdlib-js/stdlib/commit/ba0c5d0a00c8f2b5eff6321b14dd62398be26be8) - add `ndarraylike2ndarray` to namespace
-   [`e7b56b1`](https://github.com/stdlib-js/stdlib/commit/e7b56b133fffc0bf83638ab267242c25eb8a359a) - add `ndarray/ndarraylike2ndarray`
-   [`54262c8`](https://github.com/stdlib-js/stdlib/commit/54262c89e70eae566591c6e87ece69b68ca09488) - add `ndarraylike2ndarray` to namespace
-   [`5d01561`](https://github.com/stdlib-js/stdlib/commit/5d015616e9731e40d20f7d4dca6b136ae47cc9bc) - add `ndarray/base/ndarraylike2ndarray`
-   [`72ed2e1`](https://github.com/stdlib-js/stdlib/commit/72ed2e1e6331858c078564e22b6dca041f5daaca) - add `ndarray/base/map` [(#2715)](https://github.com/stdlib-js/stdlib/pull/2715)
-   [`0d360b3`](https://github.com/stdlib-js/stdlib/commit/0d360b33eba8019d2d638f265986d861ed22642a) - return index array as part of the results object
-   [`6576f4f`](https://github.com/stdlib-js/stdlib/commit/6576f4f82a2f47b2c0ffa35731efcb15a22e158a) - add `nditerInterleaveSubarrays`
-   [`25e87e4`](https://github.com/stdlib-js/stdlib/commit/25e87e46c052b2fb2bbd026a71a5ee10f4c50d3f) - add `ndarray/iter/interleave-subarrays`
-   [`4289f78`](https://github.com/stdlib-js/stdlib/commit/4289f78da1d67c5671151413b4673ec32ede26c2) - add `nditerStacks` to namespace
-   [`d256bd9`](https://github.com/stdlib-js/stdlib/commit/d256bd93e03a245d45b732ba4d8ab60e47d378d6) - add `ndarray/iter/stacks`
-   [`873b085`](https://github.com/stdlib-js/stdlib/commit/873b085ae0183426f3e8e831a50a42e2df3ba13d) - add `nditerSubarrays` to namespace
-   [`fd9a5c2`](https://github.com/stdlib-js/stdlib/commit/fd9a5c2e29508ab5b393e2273ddb7463be6affb3) - add `ndarray/iter/subarrays`
-   [`46aec25`](https://github.com/stdlib-js/stdlib/commit/46aec25aac5d4a0c8a3fd7b719dd6a080e59beb8) - add `nditerSelectDimension` to namespace
-   [`6dce19b`](https://github.com/stdlib-js/stdlib/commit/6dce19b2a2dfae6159257dab0c52a8421e0861d2) - add `ndarray/iter/select-dimension`
-   [`6e4b9eb`](https://github.com/stdlib-js/stdlib/commit/6e4b9ebc31d9629446019e37e31bfe9b180b675c) - update namespace TypeScript declarations [(#2681)](https://github.com/stdlib-js/stdlib/pull/2681)
-   [`d31e751`](https://github.com/stdlib-js/stdlib/commit/d31e7515b71dc5b76751173c7724d73d943b1473) - add `forEach` to namespace
-   [`e3fe1fa`](https://github.com/stdlib-js/stdlib/commit/e3fe1fad242ff60466807239c3d156c302885104) - add `ndarray/base/for-each`
-   [`d06165b`](https://github.com/stdlib-js/stdlib/commit/d06165bd6c491b4ad19bc2577be76cff083eda98) - add support for extending data type kind subsets with a \"generic\" data type
-   [`6ea880c`](https://github.com/stdlib-js/stdlib/commit/6ea880ccabbf770cf13a2def4f9ce806daa2b2f6) - add boolean dtype support to `ndarray/base/assign` [(#2598)](https://github.com/stdlib-js/stdlib/pull/2598)
-   [`de17de3`](https://github.com/stdlib-js/stdlib/commit/de17de32867461079aae166d5cecbecb1da7f922) - update namespace TypeScript declarations [(#2593)](https://github.com/stdlib-js/stdlib/pull/2593)
-   [`71cf5a0`](https://github.com/stdlib-js/stdlib/commit/71cf5a05a13d12aed627d332147642adc4694ab9) - add boolean dtype support to `ndarray/empty*` and `ndarray/base/empty*` packages [(#2588)](https://github.com/stdlib-js/stdlib/pull/2588)
-   [`f766a56`](https://github.com/stdlib-js/stdlib/commit/f766a563e112098dc229991c0eedb5f5b7417811) - add boolean dtype support to `ndarray/from-scalar` [(#2589)](https://github.com/stdlib-js/stdlib/pull/2589)
-   [`a360f04`](https://github.com/stdlib-js/stdlib/commit/a360f048dde8429a3ffcc60d36abe9ad33038c73) - add boolean dtype support to `ndarray/base/unary` [(#2587)](https://github.com/stdlib-js/stdlib/pull/2587)
-   [`19d4a8d`](https://github.com/stdlib-js/stdlib/commit/19d4a8da27facd0cc72b6162dc7e6b0d66d7a63c) - add boolean dtype support to `ndarray/base/nullary` [(#2586)](https://github.com/stdlib-js/stdlib/pull/2586)
-   [`979cf48`](https://github.com/stdlib-js/stdlib/commit/979cf4883141c4c5545860ac59ae056b2ecd3e43) - add `ndarray/base/assert/is-boolean-data-type` [(#2575)](https://github.com/stdlib-js/stdlib/pull/2575)
-   [`fa118f2`](https://github.com/stdlib-js/stdlib/commit/fa118f279848e1c85ea6e5cf9799f3089649214c) - add boolean dtype support to `ndarray/base/buffer` [(#2574)](https://github.com/stdlib-js/stdlib/pull/2574)
-   [`e92152b`](https://github.com/stdlib-js/stdlib/commit/e92152baba61ab358640cba9d0506d75123a5f60) - add boolean dtype support to `ndarray/defaults` [(#2551)](https://github.com/stdlib-js/stdlib/pull/2551)
-   [`16e0808`](https://github.com/stdlib-js/stdlib/commit/16e0808004b7bd4f16eea7eced5229ee1120b577) - add boolean dtype support to `ndarray/dtypes` [(#2550)](https://github.com/stdlib-js/stdlib/pull/2550)
-   [`21052a2`](https://github.com/stdlib-js/stdlib/commit/21052a211289b86b0e8a2e1f43a4d4c5b2379ffb) - add boolean dtype support to ndarray/min-dtype [(#2552)](https://github.com/stdlib-js/stdlib/pull/2552)
-   [`efecd32`](https://github.com/stdlib-js/stdlib/commit/efecd32448520402335cdf8fdb34ee88b96556b9) - add boolean dtype support to `ndarray/base/buffer-dtype` [(#2572)](https://github.com/stdlib-js/stdlib/pull/2572)
-   [`0f0dbca`](https://github.com/stdlib-js/stdlib/commit/0f0dbcaa7eddb30c09c8cc394224cd4a409b90a6) - add boolean dtype support to `ndarray/base/buffer-ctors` [(#2571)](https://github.com/stdlib-js/stdlib/pull/2571)
-   [`1cb0243`](https://github.com/stdlib-js/stdlib/commit/1cb0243d79c25ae193c058bb15ceeebad6cf3cfd) - add boolean dtype support to `ndarray/next-dtype` [(#2553)](https://github.com/stdlib-js/stdlib/pull/2553)
-   [`131d649`](https://github.com/stdlib-js/stdlib/commit/131d649c6b22a6247121db1fd380658bf4e83b65) - add boolean dtype support to `ndarray/mostly-safe-casts` [(#2554)](https://github.com/stdlib-js/stdlib/pull/2554)
-   [`4e860d8`](https://github.com/stdlib-js/stdlib/commit/4e860d827216f445b5abc569a0d7d7d7e61d83f6) - add boolean dtype support to `ndarray/same-kind-casts` [(#2555)](https://github.com/stdlib-js/stdlib/pull/2555)
-   [`29f4e2b`](https://github.com/stdlib-js/stdlib/commit/29f4e2b3786a8dcec6254b0ab6fb0d69164a673a) - add boolean dtype support to `ndarray/promotion-rules` [(#2524)](https://github.com/stdlib-js/stdlib/pull/2524)
-   [`ca687d6`](https://github.com/stdlib-js/stdlib/commit/ca687d6a8d8476309630c5a03f303c2420dc753f) - add boolean dtype support to `ndarray/safe-casts` [(#2507)](https://github.com/stdlib-js/stdlib/pull/2507)
-   [`b8bd516`](https://github.com/stdlib-js/stdlib/commit/b8bd51687cabdda74299cb37b9a5527fddd35aaa) - update namespace TypeScript declarations [(#2351)](https://github.com/stdlib-js/stdlib/pull/2351)
-   [`0adcae5`](https://github.com/stdlib-js/stdlib/commit/0adcae51386086e2ef5fb5d78402389cff776deb) - update namespace TypeScript declarations [(#1340)](https://github.com/stdlib-js/stdlib/pull/1340)
-   [`8f43afc`](https://github.com/stdlib-js/stdlib/commit/8f43afc5d9637ba35f60d35046041e5f0579f92c) - rename exported aliases
-   [`9e08caf`](https://github.com/stdlib-js/stdlib/commit/9e08caf0e897040e9b82ff104cb5a09d6b03465e) - return a `complex64` dtype ndarray if provided a Complex64 scalar
-   [`6b9e18f`](https://github.com/stdlib-js/stdlib/commit/6b9e18f625337d030eb3cd2001934696ef05bfc2) - add support for 'typed' data type kind

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`96c7ddf`](https://github.com/stdlib-js/stdlib/commit/96c7ddfdbcecc6ff60fcb56681db16463d19020e) - use computed order and fix strides in examples
-   [`e2b7fb5`](https://github.com/stdlib-js/stdlib/commit/e2b7fb5df61f15ae7dbf148ec0c0412ff434b123) - use computed order and fix strides in examples
-   [`1375823`](https://github.com/stdlib-js/stdlib/commit/1375823f58c93aeac8c687147f40e78d52adec04) - use computed order and fix strides in examples
-   [`4e6b2eb`](https://github.com/stdlib-js/stdlib/commit/4e6b2eb39e01d193302cd93ebf93dd2f42c71291) - update type for indices
-   [`c57d1d8`](https://github.com/stdlib-js/stdlib/commit/c57d1d880a32cfaff0c57744c81ef641640cddef) - return subscripts from perspective of ndarray view, not buffer
-   [`cf3f92e`](https://github.com/stdlib-js/stdlib/commit/cf3f92eddd20ec1a4106c8a34f7d7705a9a99dbc) - update include paths

</section>

<!-- /.bug-fixes -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`21052a2`](https://github.com/stdlib-js/stdlib/commit/21052a211289b86b0e8a2e1f43a4d4c5b2379ffb): return "bool" when provided a boolean

    -   To migrate, users explicitly handle "bool" return values. If "generic" is still desired, users should consolidate accordingly.

-   [`0adcae5`](https://github.com/stdlib-js/stdlib/commit/0adcae51386086e2ef5fb5d78402389cff776deb): rename exported aliases

    -   To migrate, users should consult the relevant namespace documentation and associated commits in order to determine which aliases have been renamed.

-   [`8f43afc`](https://github.com/stdlib-js/stdlib/commit/8f43afc5d9637ba35f60d35046041e5f0579f92c): rename exported aliases

    -   To migrate, users should consult the documentation for the updated
        aliases. For the most part, updating code should be as simple as
        dropping an `ndarray` or `nd` prefix. For others, they should more
        directly match, or be inferrable from, the package name.

-   [`9e08caf`](https://github.com/stdlib-js/stdlib/commit/9e08caf0e897040e9b82ff104cb5a09d6b03465e): return same dtype when provided a complex number instance

    -   To migrate, users relying on the previous behavior where anything
        complex-like resulted in a `complex128` ndarray should explicitly
        set the output dtype to 'complex128'. By default, the function will
        return an ndarray having the same dtype as a provided complex number
        instance. When a user wants to explicitly upcast a Complex64 scalar,
        the user can explicitly set the `dtype` option. The previous default
        behavior is undesirable, as we disregarded the explicit type info
        of a provided complex number scalar.

</section>

<!-- /.breaking-changes -->

<section class="issues">

### Closed Issues

This release closes the following issue:

[#2229](https://github.com/stdlib-js/stdlib/issues/2229)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`df3ed1e`](https://github.com/stdlib-js/stdlib/commit/df3ed1ee7fdc62c9f49bfa38eb1df240fb752a6e) - **docs:** update namespace ToCs _(by Athan Reines)_
-   [`6a3b3d7`](https://github.com/stdlib-js/stdlib/commit/6a3b3d731ca697a62e3d58900e1b6cb06e7667dd) - **chore:** update directories meta data _(by Athan Reines)_
-   [`ba0c5d0`](https://github.com/stdlib-js/stdlib/commit/ba0c5d0a00c8f2b5eff6321b14dd62398be26be8) - **feat:** add `ndarraylike2ndarray` to namespace _(by Athan Reines)_
-   [`e7b56b1`](https://github.com/stdlib-js/stdlib/commit/e7b56b133fffc0bf83638ab267242c25eb8a359a) - **feat:** add `ndarray/ndarraylike2ndarray` _(by Athan Reines)_
-   [`453c7f9`](https://github.com/stdlib-js/stdlib/commit/453c7f9f7c8ac5b8817b1d81f98af42570f1d0a5) - **refactor:** allow array-like objects containing submodes _(by Athan Reines)_
-   [`dd48932`](https://github.com/stdlib-js/stdlib/commit/dd489326b8dcee32f41f2ef7c2bafcaa4eb6ce46) - **docs:** fix descriptions _(by Athan Reines)_
-   [`54262c8`](https://github.com/stdlib-js/stdlib/commit/54262c89e70eae566591c6e87ece69b68ca09488) - **feat:** add `ndarraylike2ndarray` to namespace _(by Athan Reines)_
-   [`5d01561`](https://github.com/stdlib-js/stdlib/commit/5d015616e9731e40d20f7d4dca6b136ae47cc9bc) - **feat:** add `ndarray/base/ndarraylike2ndarray` _(by Athan Reines)_
-   [`72ed2e1`](https://github.com/stdlib-js/stdlib/commit/72ed2e1e6331858c078564e22b6dca041f5daaca) - **feat:** add `ndarray/base/map` [(#2715)](https://github.com/stdlib-js/stdlib/pull/2715) _(by Muhammad Haris, Athan Reines)_
-   [`96c7ddf`](https://github.com/stdlib-js/stdlib/commit/96c7ddfdbcecc6ff60fcb56681db16463d19020e) - **fix:** use computed order and fix strides in examples _(by Athan Reines)_
-   [`e2b7fb5`](https://github.com/stdlib-js/stdlib/commit/e2b7fb5df61f15ae7dbf148ec0c0412ff434b123) - **fix:** use computed order and fix strides in examples _(by Athan Reines)_
-   [`1375823`](https://github.com/stdlib-js/stdlib/commit/1375823f58c93aeac8c687147f40e78d52adec04) - **fix:** use computed order and fix strides in examples _(by Athan Reines)_
-   [`bc07347`](https://github.com/stdlib-js/stdlib/commit/bc07347c2ebd7ea17befbb91f3c422776acf0c42) - **docs:** fix strides _(by Athan Reines)_
-   [`e261bc2`](https://github.com/stdlib-js/stdlib/commit/e261bc2c64bb3ac5236abc447b9ae3f40acf31ab) - **docs:** fix strides _(by Athan Reines)_
-   [`0d360b3`](https://github.com/stdlib-js/stdlib/commit/0d360b33eba8019d2d638f265986d861ed22642a) - **feat:** return index array as part of the results object _(by Athan Reines)_
-   [`6576f4f`](https://github.com/stdlib-js/stdlib/commit/6576f4f82a2f47b2c0ffa35731efcb15a22e158a) - **feat:** add `nditerInterleaveSubarrays` _(by Athan Reines)_
-   [`25e87e4`](https://github.com/stdlib-js/stdlib/commit/25e87e46c052b2fb2bbd026a71a5ee10f4c50d3f) - **feat:** add `ndarray/iter/interleave-subarrays` _(by Athan Reines)_
-   [`4289f78`](https://github.com/stdlib-js/stdlib/commit/4289f78da1d67c5671151413b4673ec32ede26c2) - **feat:** add `nditerStacks` to namespace _(by Athan Reines)_
-   [`d256bd9`](https://github.com/stdlib-js/stdlib/commit/d256bd93e03a245d45b732ba4d8ab60e47d378d6) - **feat:** add `ndarray/iter/stacks` _(by Athan Reines)_
-   [`7a4424b`](https://github.com/stdlib-js/stdlib/commit/7a4424bd81e212e9c7534520213b696c0c64c644) - **docs:** fix comment _(by Athan Reines)_
-   [`873b085`](https://github.com/stdlib-js/stdlib/commit/873b085ae0183426f3e8e831a50a42e2df3ba13d) - **feat:** add `nditerSubarrays` to namespace _(by Athan Reines)_
-   [`fd9a5c2`](https://github.com/stdlib-js/stdlib/commit/fd9a5c2e29508ab5b393e2273ddb7463be6affb3) - **feat:** add `ndarray/iter/subarrays` _(by Athan Reines)_
-   [`46aec25`](https://github.com/stdlib-js/stdlib/commit/46aec25aac5d4a0c8a3fd7b719dd6a080e59beb8) - **feat:** add `nditerSelectDimension` to namespace _(by Athan Reines)_
-   [`6dce19b`](https://github.com/stdlib-js/stdlib/commit/6dce19b2a2dfae6159257dab0c52a8421e0861d2) - **feat:** add `ndarray/iter/select-dimension` _(by Athan Reines)_
-   [`4ec7a03`](https://github.com/stdlib-js/stdlib/commit/4ec7a031214836b442e5bce57b57b20e166ef8a4) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`0fef28c`](https://github.com/stdlib-js/stdlib/commit/0fef28ccec002134fb0ebd2db1a713404ab1db17) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`9a4b430`](https://github.com/stdlib-js/stdlib/commit/9a4b430c6013d48480cb73a266fabd9683f49b31) - **refactor:** improve type specificity _(by Athan Reines)_
-   [`5fe7f2e`](https://github.com/stdlib-js/stdlib/commit/5fe7f2e437b3bf7ff82db46944d8f928c7fc4090) - **style:** remove backticks _(by Athan Reines)_
-   [`dab89ca`](https://github.com/stdlib-js/stdlib/commit/dab89ca7cb89b404eef61ae48cfb84afec543222) - **style:** remove backticks _(by Athan Reines)_
-   [`22c4d29`](https://github.com/stdlib-js/stdlib/commit/22c4d29898e2b5bb4cb071a6b7f62536027eaf28) - **docs:** remove blank line _(by Athan Reines)_
-   [`4e6b2eb`](https://github.com/stdlib-js/stdlib/commit/4e6b2eb39e01d193302cd93ebf93dd2f42c71291) - **fix:** update type for indices _(by Athan Reines)_
-   [`c57d1d8`](https://github.com/stdlib-js/stdlib/commit/c57d1d880a32cfaff0c57744c81ef641640cddef) - **fix:** return subscripts from perspective of ndarray view, not buffer _(by Athan Reines)_
-   [`2777e4b`](https://github.com/stdlib-js/stdlib/commit/2777e4be161869d09406e3b17947d24c64b47af2) - **bench:** resolve lint errors in benchmarks _(by Athan Reines)_
-   [`6e4b9eb`](https://github.com/stdlib-js/stdlib/commit/6e4b9ebc31d9629446019e37e31bfe9b180b675c) - **feat:** update namespace TypeScript declarations [(#2681)](https://github.com/stdlib-js/stdlib/pull/2681) _(by stdlib-bot, Philipp Burckhardt)_
-   [`7ee91a5`](https://github.com/stdlib-js/stdlib/commit/7ee91a531462ec823da632c6ae8ff65a8d16549e) - **docs:** update namespace table of contents [(#2674)](https://github.com/stdlib-js/stdlib/pull/2674) _(by stdlib-bot, Athan Reines)_
-   [`d31e751`](https://github.com/stdlib-js/stdlib/commit/d31e7515b71dc5b76751173c7724d73d943b1473) - **feat:** add `forEach` to namespace _(by Athan Reines)_
-   [`147a189`](https://github.com/stdlib-js/stdlib/commit/147a1897cc5ec7c05a97f8b4d4526ed6e6f224c1) - **docs:** reorder notes _(by Athan Reines)_
-   [`e3fe1fa`](https://github.com/stdlib-js/stdlib/commit/e3fe1fad242ff60466807239c3d156c302885104) - **feat:** add `ndarray/base/for-each` _(by Athan Reines)_
-   [`cace2b4`](https://github.com/stdlib-js/stdlib/commit/cace2b43ed6624d28afdc5d85fb6551f7f0155b1) - **test:** add tests to `ndarray/base/nullary` [(#2663)](https://github.com/stdlib-js/stdlib/pull/2663) _(by Muhammad Haris, Athan Reines)_
-   [`468eb7f`](https://github.com/stdlib-js/stdlib/commit/468eb7f2d12876dc0713c081a53043961c70feda) - **test:** add tests to `ndarray/base/nullary` [(#2655)](https://github.com/stdlib-js/stdlib/pull/2655) _(by Muhammad Haris, Athan Reines)_
-   [`fa34b48`](https://github.com/stdlib-js/stdlib/commit/fa34b48968bddc6eb016fd4991833d7942e2a9a9) - **test:** add tests to `ndarray/base/nullary` [(#2652)](https://github.com/stdlib-js/stdlib/pull/2652) _(by Muhammad Haris, Athan Reines)_
-   [`0dfdd7d`](https://github.com/stdlib-js/stdlib/commit/0dfdd7da997c13178f0a2bd7a9895a4618629a46) - **test:** add tests to `ndarray/base/nullary` [(#2645)](https://github.com/stdlib-js/stdlib/pull/2645) _(by Muhammad Haris, Athan Reines)_
-   [`14a2930`](https://github.com/stdlib-js/stdlib/commit/14a2930e995e2a92b2886146514c82f637807724) - **test:** add tests to `ndarray/base/nullary` [(#2644)](https://github.com/stdlib-js/stdlib/pull/2644) _(by Muhammad Haris, Athan Reines)_
-   [`06b4d43`](https://github.com/stdlib-js/stdlib/commit/06b4d4334a2c56bb39787c902fadfb9bb794779d) - **test:** add tests to `ndarray/base/nullary` [(#2634)](https://github.com/stdlib-js/stdlib/pull/2634) _(by Muhammad Haris, Athan Reines)_
-   [`e4cd553`](https://github.com/stdlib-js/stdlib/commit/e4cd5534b04ce1c7277126fdd1811b845f95d1f2) - **test:** add tests to `ndarray/base/nullary` [(#2609)](https://github.com/stdlib-js/stdlib/pull/2609) _(by Muhammad Haris, Athan Reines)_
-   [`32bbcb3`](https://github.com/stdlib-js/stdlib/commit/32bbcb3b3dae1f028fd18166ee7875a93d44d0ee) - **refactor:** update paths _(by Athan Reines)_
-   [`8d4c46b`](https://github.com/stdlib-js/stdlib/commit/8d4c46b10ca912401e0ff0caa37a17cd3c443c2f) - **refactor:** update paths _(by Athan Reines)_
-   [`ed9c0a5`](https://github.com/stdlib-js/stdlib/commit/ed9c0a5e55ff09af3dd6af8c38615480e2c1828e) - **refactor:** update paths _(by Athan Reines)_
-   [`18b3c79`](https://github.com/stdlib-js/stdlib/commit/18b3c79c5035c7082618b7379cd6576e64393a96) - **refactor:** update paths _(by Athan Reines)_
-   [`9abdead`](https://github.com/stdlib-js/stdlib/commit/9abdead65457225ccbf44f4bab8caf96167a71c5) - **test:** add tests for three-dimensional arrays [(#2599)](https://github.com/stdlib-js/stdlib/pull/2599) _(by Muhammad Haris, Athan Reines)_
-   [`d04dcbd`](https://github.com/stdlib-js/stdlib/commit/d04dcbd6dc3b0bf4a89bd3947d317fa5ff15bb38) - **docs:** remove private annotations in C comments _(by Philipp Burckhardt)_
-   [`d06165b`](https://github.com/stdlib-js/stdlib/commit/d06165bd6c491b4ad19bc2577be76cff083eda98) - **feat:** add support for extending data type kind subsets with a \"generic\" data type _(by Athan Reines)_
-   [`6ea880c`](https://github.com/stdlib-js/stdlib/commit/6ea880ccabbf770cf13a2def4f9ce806daa2b2f6) - **feat:** add boolean dtype support to `ndarray/base/assign` [(#2598)](https://github.com/stdlib-js/stdlib/pull/2598) _(by Jaysukh Makvana, Athan Reines)_
-   [`903c51c`](https://github.com/stdlib-js/stdlib/commit/903c51c7d0a06d9186a6f2be1b01fa25f770a3eb) - **test:** add tests to `@stdlib/ndarray/base/nullary` [(#2350)](https://github.com/stdlib-js/stdlib/pull/2350) _(by Muhammad Haris, Athan Reines)_
-   [`de17de3`](https://github.com/stdlib-js/stdlib/commit/de17de32867461079aae166d5cecbecb1da7f922) - **feat:** update namespace TypeScript declarations [(#2593)](https://github.com/stdlib-js/stdlib/pull/2593) _(by stdlib-bot, Athan Reines)_
-   [`71cf5a0`](https://github.com/stdlib-js/stdlib/commit/71cf5a05a13d12aed627d332147642adc4694ab9) - **feat:** add boolean dtype support to `ndarray/empty*` and `ndarray/base/empty*` packages [(#2588)](https://github.com/stdlib-js/stdlib/pull/2588) _(by Jaysukh Makvana, Athan Reines)_
-   [`f766a56`](https://github.com/stdlib-js/stdlib/commit/f766a563e112098dc229991c0eedb5f5b7417811) - **feat:** add boolean dtype support to `ndarray/from-scalar` [(#2589)](https://github.com/stdlib-js/stdlib/pull/2589) _(by Jaysukh Makvana, Athan Reines)_
-   [`a360f04`](https://github.com/stdlib-js/stdlib/commit/a360f048dde8429a3ffcc60d36abe9ad33038c73) - **feat:** add boolean dtype support to `ndarray/base/unary` [(#2587)](https://github.com/stdlib-js/stdlib/pull/2587) _(by Jaysukh Makvana)_
-   [`19d4a8d`](https://github.com/stdlib-js/stdlib/commit/19d4a8da27facd0cc72b6162dc7e6b0d66d7a63c) - **feat:** add boolean dtype support to `ndarray/base/nullary` [(#2586)](https://github.com/stdlib-js/stdlib/pull/2586) _(by Jaysukh Makvana)_
-   [`c067b6c`](https://github.com/stdlib-js/stdlib/commit/c067b6c990c99b8f4cf315b5378af8574098962b) - **docs:** update namespace table of contents [(#2576)](https://github.com/stdlib-js/stdlib/pull/2576) _(by stdlib-bot, Philipp Burckhardt)_
-   [`d71c3a9`](https://github.com/stdlib-js/stdlib/commit/d71c3a91bd81b7dff1a24b151ef429c427e5875b) - **docs:** update namespace TypeScript declarations [(#2584)](https://github.com/stdlib-js/stdlib/pull/2584) _(by stdlib-bot, Athan Reines)_
-   [`979cf48`](https://github.com/stdlib-js/stdlib/commit/979cf4883141c4c5545860ac59ae056b2ecd3e43) - **feat:** add `ndarray/base/assert/is-boolean-data-type` [(#2575)](https://github.com/stdlib-js/stdlib/pull/2575) _(by Jaysukh Makvana, Athan Reines)_
-   [`fa118f2`](https://github.com/stdlib-js/stdlib/commit/fa118f279848e1c85ea6e5cf9799f3089649214c) - **feat:** add boolean dtype support to `ndarray/base/buffer` [(#2574)](https://github.com/stdlib-js/stdlib/pull/2574) _(by Jaysukh Makvana, Athan Reines)_
-   [`e92152b`](https://github.com/stdlib-js/stdlib/commit/e92152baba61ab358640cba9d0506d75123a5f60) - **feat:** add boolean dtype support to `ndarray/defaults` [(#2551)](https://github.com/stdlib-js/stdlib/pull/2551) _(by Jaysukh Makvana, Athan Reines)_
-   [`16e0808`](https://github.com/stdlib-js/stdlib/commit/16e0808004b7bd4f16eea7eced5229ee1120b577) - **feat:** add boolean dtype support to `ndarray/dtypes` [(#2550)](https://github.com/stdlib-js/stdlib/pull/2550) _(by Jaysukh Makvana, Athan Reines)_
-   [`21052a2`](https://github.com/stdlib-js/stdlib/commit/21052a211289b86b0e8a2e1f43a4d4c5b2379ffb) - **feat:** add boolean dtype support to ndarray/min-dtype [(#2552)](https://github.com/stdlib-js/stdlib/pull/2552) _(by Jaysukh Makvana, Athan Reines)_
-   [`efecd32`](https://github.com/stdlib-js/stdlib/commit/efecd32448520402335cdf8fdb34ee88b96556b9) - **feat:** add boolean dtype support to `ndarray/base/buffer-dtype` [(#2572)](https://github.com/stdlib-js/stdlib/pull/2572) _(by Jaysukh Makvana, Athan Reines)_
-   [`0f0dbca`](https://github.com/stdlib-js/stdlib/commit/0f0dbcaa7eddb30c09c8cc394224cd4a409b90a6) - **feat:** add boolean dtype support to `ndarray/base/buffer-ctors` [(#2571)](https://github.com/stdlib-js/stdlib/pull/2571) _(by Jaysukh Makvana, Athan Reines)_
-   [`1cb0243`](https://github.com/stdlib-js/stdlib/commit/1cb0243d79c25ae193c058bb15ceeebad6cf3cfd) - **feat:** add boolean dtype support to `ndarray/next-dtype` [(#2553)](https://github.com/stdlib-js/stdlib/pull/2553) _(by Jaysukh Makvana)_
-   [`131d649`](https://github.com/stdlib-js/stdlib/commit/131d649c6b22a6247121db1fd380658bf4e83b65) - **feat:** add boolean dtype support to `ndarray/mostly-safe-casts` [(#2554)](https://github.com/stdlib-js/stdlib/pull/2554) _(by Jaysukh Makvana, Athan Reines)_
-   [`4e860d8`](https://github.com/stdlib-js/stdlib/commit/4e860d827216f445b5abc569a0d7d7d7e61d83f6) - **feat:** add boolean dtype support to `ndarray/same-kind-casts` [(#2555)](https://github.com/stdlib-js/stdlib/pull/2555) _(by Jaysukh Makvana)_
-   [`29f4e2b`](https://github.com/stdlib-js/stdlib/commit/29f4e2b3786a8dcec6254b0ab6fb0d69164a673a) - **feat:** add boolean dtype support to `ndarray/promotion-rules` [(#2524)](https://github.com/stdlib-js/stdlib/pull/2524) _(by Jaysukh Makvana)_
-   [`41a5c49`](https://github.com/stdlib-js/stdlib/commit/41a5c4954cc46899abfe20145987627b2e86fc94) - **test:** update tests in `ndarray/base/*` to support boolean dtypes [(#2505)](https://github.com/stdlib-js/stdlib/pull/2505) _(by Jaysukh Makvana, Athan Reines)_
-   [`ca687d6`](https://github.com/stdlib-js/stdlib/commit/ca687d6a8d8476309630c5a03f303c2420dc753f) - **feat:** add boolean dtype support to `ndarray/safe-casts` [(#2507)](https://github.com/stdlib-js/stdlib/pull/2507) _(by Jaysukh Makvana, Athan Reines)_
-   [`b8bd516`](https://github.com/stdlib-js/stdlib/commit/b8bd51687cabdda74299cb37b9a5527fddd35aaa) - **feat:** update namespace TypeScript declarations [(#2351)](https://github.com/stdlib-js/stdlib/pull/2351) _(by stdlib-bot, Philipp Burckhardt)_
-   [`539fc72`](https://github.com/stdlib-js/stdlib/commit/539fc725d1fea6738862de98e3f3c6385fbdc0e6) - **style:** fix indentation _(by Athan Reines)_
-   [`71b0621`](https://github.com/stdlib-js/stdlib/commit/71b06218afbce673efa51c4704f26637a27a1d1c) - **refactor:** ensure enumeration constants match BLAS layouts _(by Athan Reines)_
-   [`cf3f92e`](https://github.com/stdlib-js/stdlib/commit/cf3f92eddd20ec1a4106c8a34f7d7705a9a99dbc) - **fix:** update include paths _(by Athan Reines)_
-   [`75d4f83`](https://github.com/stdlib-js/stdlib/commit/75d4f83cb85610d23a04dc21a03f8075f6d3665f) - **refactor:** update require and include paths _(by Athan Reines)_
-   [`8a7e5fb`](https://github.com/stdlib-js/stdlib/commit/8a7e5fb11dee8930ac73b69302065a701966146a) - **chore:** address lint errors _(by Philipp Burckhardt)_
-   [`b0e93c7`](https://github.com/stdlib-js/stdlib/commit/b0e93c779d0ea7c8f8bae337baa190651c20151c) - **docs:** update related packages sections [(#2155)](https://github.com/stdlib-js/stdlib/pull/2155) _(by stdlib-bot)_
-   [`39b8176`](https://github.com/stdlib-js/stdlib/commit/39b81766b9d8a5e89ba4a26e5ea07f6413b46973) - **docs:** update namespace table of contents [(#1341)](https://github.com/stdlib-js/stdlib/pull/1341) _(by stdlib-bot, Athan Reines)_
-   [`0adcae5`](https://github.com/stdlib-js/stdlib/commit/0adcae51386086e2ef5fb5d78402389cff776deb) - **feat:** update namespace TypeScript declarations [(#1340)](https://github.com/stdlib-js/stdlib/pull/1340) _(by stdlib-bot, Athan Reines)_
-   [`8f43afc`](https://github.com/stdlib-js/stdlib/commit/8f43afc5d9637ba35f60d35046041e5f0579f92c) - **feat:** rename exported aliases _(by Athan Reines)_
-   [`7137673`](https://github.com/stdlib-js/stdlib/commit/7137673f0798ef13d7c9fd7becf78e557b1d583b) - **docs:** update related packages sections (#1315) _(by stdlib-bot)_
-   [`9e08caf`](https://github.com/stdlib-js/stdlib/commit/9e08caf0e897040e9b82ff104cb5a09d6b03465e) - **feat:** return a `complex64` dtype ndarray if provided a Complex64 scalar _(by Athan Reines)_
-   [`2c0d176`](https://github.com/stdlib-js/stdlib/commit/2c0d176ac196f519dde40c745cc93e3420d1de15) - **refactor:** dynamically query default dtypes _(by Athan Reines)_
-   [`6b9e18f`](https://github.com/stdlib-js/stdlib/commit/6b9e18f625337d030eb3cd2001934696ef05bfc2) - **feat:** add support for 'typed' data type kind _(by Athan Reines)_
-   [`b501073`](https://github.com/stdlib-js/stdlib/commit/b5010734a696fcd8b0415dfbf302636d408a33e3) - **bench:** simplify array access logic to avoid influencing results _(by Athan Reines)_
-   [`0ad4756`](https://github.com/stdlib-js/stdlib/commit/0ad4756c8d54c35bd503e14d78f5133f6cd6a09d) - **docs:** update examples _(by Athan Reines)_
-   [`e8cab88`](https://github.com/stdlib-js/stdlib/commit/e8cab8848dec80fd00d4355169db890b556fd128) - **docs:** update examples _(by Athan Reines)_
-   [`4c4509f`](https://github.com/stdlib-js/stdlib/commit/4c4509f9a4c6a8aec7dbe57ae8a5d732af2a0095) - **docs:** update examples _(by Athan Reines)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 4 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Jaysukh Makvana
-   Muhammad Haris
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.1">

## 0.2.1 (2024-02-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.2.0">

## 0.2.0 (2024-02-05)

<section class="features">

### Features

-   [`2693e3b`](https://github.com/stdlib-js/stdlib/commit/2693e3b3f0382542a51fc57d78e9ab59e2dc0681) - update namespace TypeScript declarations [(#1287)](https://github.com/stdlib-js/stdlib/pull/1287)
-   [`babf9b1`](https://github.com/stdlib-js/stdlib/commit/babf9b181c3a196d6541e7d7347b263d8844480e) - add `ndat` to namespace
-   [`c553280`](https://github.com/stdlib-js/stdlib/commit/c55328043b8ede3ff02562cb27fc005ef80bb150) - add `ndarray/at`
-   [`c73cbe7`](https://github.com/stdlib-js/stdlib/commit/c73cbe76e440cf2e4211467d0db69d752409054d) - add support for returning dimension indices
-   [`68413e0`](https://github.com/stdlib-js/stdlib/commit/68413e05376206b18c4ff8662a8568a189dad77e) - update namespace TypeScript declarations [(#1221)](https://github.com/stdlib-js/stdlib/pull/1221)
-   [`7680fb8`](https://github.com/stdlib-js/stdlib/commit/7680fb8c8acf1515e6e77ebf59ff1529bb13066d) - add `numelDimension` to namespace
-   [`1124fc6`](https://github.com/stdlib-js/stdlib/commit/1124fc69bbbda00bdaebf3b825795fecd06ce537) - add `ndarray/numel-dimension`
-   [`46c964b`](https://github.com/stdlib-js/stdlib/commit/46c964b8697cd49865726bcf1bf37574a5ff6386) - add `numelDimension` to namespace
-   [`6224528`](https://github.com/stdlib-js/stdlib/commit/62245282f95e98d2fe25e5aadc92f9d196ff25c5) - add `ndarray/base/numel-dimension`
-   [`e90a075`](https://github.com/stdlib-js/stdlib/commit/e90a075eea2dbfe41a5b19209226316544f95f4d) - improve type specificity of return type and update examples
-   [`2e7df3f`](https://github.com/stdlib-js/stdlib/commit/2e7df3f99cdcdd34675503027c26af5d8d47630a) - add `ndarrayFlag` to namespace
-   [`54c0fd9`](https://github.com/stdlib-js/stdlib/commit/54c0fd9fa9efd14e3fd6033e03b3769841d6cf2d) - add `ndarray/flag`
-   [`2abfe17`](https://github.com/stdlib-js/stdlib/commit/2abfe170316726b7ad02d21a7cb84a25c5434e69) - add `ndarrayFlags` to namespace
-   [`04502ec`](https://github.com/stdlib-js/stdlib/commit/04502ecbc5c181ca74a2da97c122fd3b7622a987) - add `ndarray/flags`
-   [`36d1ecc`](https://github.com/stdlib-js/stdlib/commit/36d1eccee290162d423283a088d9467f3a06d475) - add `flag` to namespace
-   [`e557f2b`](https://github.com/stdlib-js/stdlib/commit/e557f2bd167692a6d0c67e8b9b0133a72d91903c) - add `ndarray/base/flag`
-   [`25bde3f`](https://github.com/stdlib-js/stdlib/commit/25bde3f0411e0256e1f93ab2537ece9eefebd5df) - add `flags` to namespace
-   [`181c73e`](https://github.com/stdlib-js/stdlib/commit/181c73e2f2b9a88ddfe95df533e975a1b1c3a469) - add `ndarray/base/flags`
-   [`66a9552`](https://github.com/stdlib-js/stdlib/commit/66a9552307adeddf5d721940938f8d6f492a59b6) - add `maybeBroadcastArrays` to namespace
-   [`5d0f444`](https://github.com/stdlib-js/stdlib/commit/5d0f444b334e2621c96e187a825d92bf410f8d03) - add `ndarray/maybe-broadcast-arrays`
-   [`32f45b3`](https://github.com/stdlib-js/stdlib/commit/32f45b31c64957bd6bd2a612eeae35d2a4506a5b) - add `broadcastArrays` to namespace
-   [`f3b79c9`](https://github.com/stdlib-js/stdlib/commit/f3b79c9696d2db950fb28874e4ca8d2562bd38f7) - add `ndarray/broadcast-arrays`
-   [`b97dcf0`](https://github.com/stdlib-js/stdlib/commit/b97dcf02f8b10885152891ba521f3ed72706d397) - add `maybeBroadcastArrays` to namespace
-   [`74d4f9f`](https://github.com/stdlib-js/stdlib/commit/74d4f9f193420a70ea40fb576d667d582da5cd6f) - add `ndarray/base/maybe-broadcast-arrays`
-   [`dc5bb62`](https://github.com/stdlib-js/stdlib/commit/dc5bb62c65148f6d6dadb351a2b9d0a26134473d) - add `broadcastArrays` to namespace
-   [`d47c764`](https://github.com/stdlib-js/stdlib/commit/d47c7648f41c6622489321f7ee36b875acd117f6) - add `ndarray/base/broadcast-arrays`
-   [`b1e4cca`](https://github.com/stdlib-js/stdlib/commit/b1e4cca30147188064b2275a0242a0334befbcd1) - update namespace exports
-   [`783804d`](https://github.com/stdlib-js/stdlib/commit/783804dbc9b3899c5227c5593e0ca1e8a6a9f195) - update namespace TypeScript declarations [(#1170)](https://github.com/stdlib-js/stdlib/pull/1170)
-   [`fca85b7`](https://github.com/stdlib-js/stdlib/commit/fca85b7d10fc3a84033633cfa6034521a6d5aa42) - add `ndsliceFrom` to namespace
-   [`d0a8bea`](https://github.com/stdlib-js/stdlib/commit/d0a8bea89869e7f72528bae02b7b81ea4430f3f1) - add `ndarray/slice-from`
-   [`e391499`](https://github.com/stdlib-js/stdlib/commit/e3914991ac1b77626f7a10051930f53af0344470) - add `ndarrayStride` to namespace
-   [`eeb2bdd`](https://github.com/stdlib-js/stdlib/commit/eeb2bddf52087c4de74898de681e090cec03426d) - add `ndarray/stride`
-   [`9f19a74`](https://github.com/stdlib-js/stdlib/commit/9f19a74b5e8907f2925f3bc21f002a260031c564) - add `stride` to namespace
-   [`b4aa572`](https://github.com/stdlib-js/stdlib/commit/b4aa5729cbf528faac2a81b2bf73d11f9f3ad39f) - add `ndarray/base/stride`
-   [`d138eac`](https://github.com/stdlib-js/stdlib/commit/d138eacc068299ac8b928e1f65f6731da68dbcc9) - add `ndsliceTo` to namespace
-   [`44dcbe6`](https://github.com/stdlib-js/stdlib/commit/44dcbe692ae45e070dcd125a801c0f9db73c2f30) - add `ndarray/slice-to`
-   [`f3d3f4f`](https://github.com/stdlib-js/stdlib/commit/f3d3f4f4d69804a3f31bdb542abf1aca9f3576d9) - add a `factory` method to allow for partial application
-   [`dd80dd0`](https://github.com/stdlib-js/stdlib/commit/dd80dd06ee514621c7cda8acea17c06add946336) - add support for `normalize` index mode
-   [`12102f1`](https://github.com/stdlib-js/stdlib/commit/12102f1b974064f4c0ca0156e435e9299ad75c68) - add support for `normalize` index mode
-   [`274da55`](https://github.com/stdlib-js/stdlib/commit/274da55cfd025bbc1f1bf59d5c7e71ed12250ae4) - add support for `normalize` index mode
-   [`5363916`](https://github.com/stdlib-js/stdlib/commit/5363916b97a8b70622fff6d8663760d3582e4336) - add support for `normalize` index mode
-   [`8e18e43`](https://github.com/stdlib-js/stdlib/commit/8e18e43bbd0b553e32bd5e8df1d36d4a8cc9d8c3) - add support for `normalize` index mode
-   [`6ee30cd`](https://github.com/stdlib-js/stdlib/commit/6ee30cdbe8fe3148bf6b0316db4303da154e10c3) - document support for `normalize` index mode
-   [`4ea3975`](https://github.com/stdlib-js/stdlib/commit/4ea39750d4b9d772deb1b4ee374275e3ee995599) - document support for `normalize` index mode
-   [`cc475bc`](https://github.com/stdlib-js/stdlib/commit/cc475bc4eb69351b15b231bf42257744e25635cd) - document support for `normalize` index mode
-   [`55928ab`](https://github.com/stdlib-js/stdlib/commit/55928abe7265b9edf33b2aae02acaabe567ce4b2) - document support for `normalize` index mode
-   [`9ed4346`](https://github.com/stdlib-js/stdlib/commit/9ed4346eb686d5c3d95467dfd8db4a6f5ef5fb6b) - document support for `normalize` index mode
-   [`5c9d067`](https://github.com/stdlib-js/stdlib/commit/5c9d067cfaf35e20ff0dde4943f9e75a9ceb6037) - add tests and update docs for `normalize` index mode support
-   [`a7d2960`](https://github.com/stdlib-js/stdlib/commit/a7d2960bebae832e80d61cadeb2a1b6d719f0db1) - add support for returning a normalized index
-   [`8a27986`](https://github.com/stdlib-js/stdlib/commit/8a279869a4a7c154d239f4e7af037833350e208f) - add support for `normalize` index mode
-   [`272081f`](https://github.com/stdlib-js/stdlib/commit/272081ff11f0b57f3d83f61abc409dbc3aa74821) - add support for a `normalize` index mode
-   [`d9952f2`](https://github.com/stdlib-js/stdlib/commit/d9952f2a25042570dfe5b20a2dacc4a07cec81c4) - update namespace TypeScript declarations [(#1128)](https://github.com/stdlib-js/stdlib/pull/1128)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`452059f`](https://github.com/stdlib-js/stdlib/commit/452059f1b75eff6c5f3d9153be44616427e3ae3d) - add missing `format` call
-   [`c8241c2`](https://github.com/stdlib-js/stdlib/commit/c8241c254b2ab5e5116f293ad2f8165c38ac9f4e) - ensure ability to return an empty slice in strict mode
-   [`08d72b4`](https://github.com/stdlib-js/stdlib/commit/08d72b4a33847fd4ce8da0eca7875eaac118e68c) - improve type declarations
-   [`def989d`](https://github.com/stdlib-js/stdlib/commit/def989d20c35d4cb0834e91324177abc8f522626) - resolve type declaration typo by removing stray lint directive
-   [`f204b3f`](https://github.com/stdlib-js/stdlib/commit/f204b3fd61259968e39e91aa3579df62c6fda2ca) - resolve type declaration typo by removing stray lint directive [(#1133)](https://github.com/stdlib-js/stdlib/pull/1133)
-   [`6134859`](https://github.com/stdlib-js/stdlib/commit/61348590284d468ea52a07c51a68219407588757) - flatten nested arrays in (co)lexicographic order
-   [`ba92c62`](https://github.com/stdlib-js/stdlib/commit/ba92c62429e3f7165f526c72ad37824283b459d7) - remove related section
-   [`e3a8985`](https://github.com/stdlib-js/stdlib/commit/e3a898537dc0ff2e08c24fbb5a6e58c6394fcd0c) - move links
-   [`8fccaaa`](https://github.com/stdlib-js/stdlib/commit/8fccaaa1d2ce14f2ee512f0ea307b53f9bd16211) - move links

</section>

<!-- /.bug-fixes -->

<section class="commits">

### Commits

<details>

-   [`42b1c7e`](https://github.com/stdlib-js/stdlib/commit/42b1c7e18fadf89854f359a3a01cf37c66dd66cc) - **docs:** update related packages sections [(#1290)](https://github.com/stdlib-js/stdlib/pull/1290) _(by stdlib-bot)_
-   [`2693e3b`](https://github.com/stdlib-js/stdlib/commit/2693e3b3f0382542a51fc57d78e9ab59e2dc0681) - **feat:** update namespace TypeScript declarations [(#1287)](https://github.com/stdlib-js/stdlib/pull/1287) _(by stdlib-bot, Athan Reines)_
-   [`08e9376`](https://github.com/stdlib-js/stdlib/commit/08e9376a82d3641f0482a83c7d8ad39ce8a63ae6) - **docs:** update namespace table of contents [(#1288)](https://github.com/stdlib-js/stdlib/pull/1288) _(by stdlib-bot, Athan Reines)_
-   [`babf9b1`](https://github.com/stdlib-js/stdlib/commit/babf9b181c3a196d6541e7d7347b263d8844480e) - **feat:** add `ndat` to namespace _(by Athan Reines)_
-   [`c553280`](https://github.com/stdlib-js/stdlib/commit/c55328043b8ede3ff02562cb27fc005ef80bb150) - **feat:** add `ndarray/at` _(by Athan Reines)_
-   [`f04074a`](https://github.com/stdlib-js/stdlib/commit/f04074abd0c151f1b92c58b8cd71ecb9279803e0) - **docs:** update related packages sections [(#1276)](https://github.com/stdlib-js/stdlib/pull/1276) _(by stdlib-bot)_
-   [`c73cbe7`](https://github.com/stdlib-js/stdlib/commit/c73cbe76e440cf2e4211467d0db69d752409054d) - **feat:** add support for returning dimension indices _(by Athan Reines)_
-   [`a33d506`](https://github.com/stdlib-js/stdlib/commit/a33d506252c11f20153e0de408996ee8798bb4ae) - **docs:** fix comments _(by Athan Reines)_
-   [`8cec00e`](https://github.com/stdlib-js/stdlib/commit/8cec00e2ba3e5a446a378a932beae01eb400ea8a) - **docs:** fix copy-paste error _(by Athan Reines)_
-   [`1e909db`](https://github.com/stdlib-js/stdlib/commit/1e909dbafa41bfc46d3f5525a73b5f46cd7a5392) - **docs:** update related packages sections [(#1267)](https://github.com/stdlib-js/stdlib/pull/1267) _(by stdlib-bot)_
-   [`e8cf70a`](https://github.com/stdlib-js/stdlib/commit/e8cf70aa37d29998ec2b4c31f21e41c0ac8c4006) - **docs:** update related packages sections [(#1263)](https://github.com/stdlib-js/stdlib/pull/1263) _(by stdlib-bot)_
-   [`d2d2b70`](https://github.com/stdlib-js/stdlib/commit/d2d2b707e954b400b72b7b9f158164d026d09636) - **docs:** update related packages sections [(#1261)](https://github.com/stdlib-js/stdlib/pull/1261) _(by stdlib-bot)_
-   [`68413e0`](https://github.com/stdlib-js/stdlib/commit/68413e05376206b18c4ff8662a8568a189dad77e) - **feat:** update namespace TypeScript declarations [(#1221)](https://github.com/stdlib-js/stdlib/pull/1221) _(by stdlib-bot, Philipp Burckhardt)_
-   [`f1ab4d8`](https://github.com/stdlib-js/stdlib/commit/f1ab4d8fc34236a8651961095815548871db7ccd) - **refactor:** remove export of unready function _(by Philipp Burckhardt)_
-   [`96489fa`](https://github.com/stdlib-js/stdlib/commit/96489fa603a2920bef92fb38b49ca9468851714d) - **docs:** update namespace table of contents [(#1251)](https://github.com/stdlib-js/stdlib/pull/1251) _(by stdlib-bot, Philipp Burckhardt)_
-   [`dea49e0`](https://github.com/stdlib-js/stdlib/commit/dea49e03ab5571233e3da26835a6a6d3256d5737) - **docs:** use single quotes in require calls instead of backticks _(by Philipp Burckhardt)_
-   [`5c8d407`](https://github.com/stdlib-js/stdlib/commit/5c8d407a1ae6fb6128343b7465741922369d500a) - **docs:** update related packages sections [(#1255)](https://github.com/stdlib-js/stdlib/pull/1255) _(by stdlib-bot)_
-   [`ebde8f6`](https://github.com/stdlib-js/stdlib/commit/ebde8f607ac62b5a33c48347394ef592e2acd74c) - **test:** fix test descriptions _(by Athan Reines)_
-   [`95a9ea6`](https://github.com/stdlib-js/stdlib/commit/95a9ea6d7b6ab41d523232bb34022e490afb2fa9) - **test:** fix test descriptions _(by Athan Reines)_
-   [`8affb20`](https://github.com/stdlib-js/stdlib/commit/8affb20402cfd15cf33663a601541b36cc7edb56) - **docs:** update related packages sections [(#1248)](https://github.com/stdlib-js/stdlib/pull/1248) _(by stdlib-bot)_
-   [`7680fb8`](https://github.com/stdlib-js/stdlib/commit/7680fb8c8acf1515e6e77ebf59ff1529bb13066d) - **feat:** add `numelDimension` to namespace _(by Athan Reines)_
-   [`1124fc6`](https://github.com/stdlib-js/stdlib/commit/1124fc69bbbda00bdaebf3b825795fecd06ce537) - **feat:** add `ndarray/numel-dimension` _(by Athan Reines)_
-   [`46c964b`](https://github.com/stdlib-js/stdlib/commit/46c964b8697cd49865726bcf1bf37574a5ff6386) - **feat:** add `numelDimension` to namespace _(by Athan Reines)_
-   [`6224528`](https://github.com/stdlib-js/stdlib/commit/62245282f95e98d2fe25e5aadc92f9d196ff25c5) - **feat:** add `ndarray/base/numel-dimension` _(by Athan Reines)_
-   [`82e6932`](https://github.com/stdlib-js/stdlib/commit/82e69321894166757380db502db9241db7821616) - **test:** fix test description and function invocations _(by Athan Reines)_
-   [`1b94b32`](https://github.com/stdlib-js/stdlib/commit/1b94b32f45d7f1728d5b352043fa0dda99fbbaab) - **test:** fix test description _(by Athan Reines)_
-   [`a405ab5`](https://github.com/stdlib-js/stdlib/commit/a405ab5dd0d868566f7e4efe2dcf605908367632) - **refactor:** use base utility to resolve an ndarray flag _(by Athan Reines)_
-   [`452059f`](https://github.com/stdlib-js/stdlib/commit/452059f1b75eff6c5f3d9153be44616427e3ae3d) - **fix:** add missing `format` call _(by Athan Reines)_
-   [`e90a075`](https://github.com/stdlib-js/stdlib/commit/e90a075eea2dbfe41a5b19209226316544f95f4d) - **feat:** improve type specificity of return type and update examples _(by Athan Reines)_
-   [`a6eb07f`](https://github.com/stdlib-js/stdlib/commit/a6eb07f21ba96025798827e611c337d4239492aa) - **docs:** update namespace table of contents [(#1245)](https://github.com/stdlib-js/stdlib/pull/1245) _(by stdlib-bot, Athan Reines)_
-   [`6bbca95`](https://github.com/stdlib-js/stdlib/commit/6bbca954939bdbfbfd31fe8c402bc06cdb1addf7) - **refactor:** test for number primitive _(by Athan Reines)_
-   [`a553fb9`](https://github.com/stdlib-js/stdlib/commit/a553fb98429007e306fa7a091d5092341a672b51) - **test:** fix broken tests _(by Athan Reines)_
-   [`2e7df3f`](https://github.com/stdlib-js/stdlib/commit/2e7df3f99cdcdd34675503027c26af5d8d47630a) - **feat:** add `ndarrayFlag` to namespace _(by Athan Reines)_
-   [`54c0fd9`](https://github.com/stdlib-js/stdlib/commit/54c0fd9fa9efd14e3fd6033e03b3769841d6cf2d) - **feat:** add `ndarray/flag` _(by Athan Reines)_
-   [`7e1700c`](https://github.com/stdlib-js/stdlib/commit/7e1700c858e6cc93086ef4ac25d41c2ac12de629) - **docs:** fix description _(by Athan Reines)_
-   [`2abfe17`](https://github.com/stdlib-js/stdlib/commit/2abfe170316726b7ad02d21a7cb84a25c5434e69) - **feat:** add `ndarrayFlags` to namespace _(by Athan Reines)_
-   [`04502ec`](https://github.com/stdlib-js/stdlib/commit/04502ecbc5c181ca74a2da97c122fd3b7622a987) - **feat:** add `ndarray/flags` _(by Athan Reines)_
-   [`8713747`](https://github.com/stdlib-js/stdlib/commit/87137479521daec5b4df0376fe9038107727d7b2) - **refactor:** preserve type information for individual flags _(by Athan Reines)_
-   [`558baf5`](https://github.com/stdlib-js/stdlib/commit/558baf5c1626333a9a198c75fc0889ddc131e489) - **refactor:** use `Flags` interface _(by Athan Reines)_
-   [`36d1ecc`](https://github.com/stdlib-js/stdlib/commit/36d1eccee290162d423283a088d9467f3a06d475) - **feat:** add `flag` to namespace _(by Athan Reines)_
-   [`e557f2b`](https://github.com/stdlib-js/stdlib/commit/e557f2bd167692a6d0c67e8b9b0133a72d91903c) - **feat:** add `ndarray/base/flag` _(by Athan Reines)_
-   [`9b87012`](https://github.com/stdlib-js/stdlib/commit/9b87012e598bd0d2692af5d59332cb0e2231e9e8) - **docs:** update related packages sections [(#1243)](https://github.com/stdlib-js/stdlib/pull/1243) _(by stdlib-bot)_
-   [`25bde3f`](https://github.com/stdlib-js/stdlib/commit/25bde3f0411e0256e1f93ab2537ece9eefebd5df) - **feat:** add `flags` to namespace _(by Athan Reines)_
-   [`181c73e`](https://github.com/stdlib-js/stdlib/commit/181c73e2f2b9a88ddfe95df533e975a1b1c3a469) - **feat:** add `ndarray/base/flags` _(by Athan Reines)_
-   [`053eb7a`](https://github.com/stdlib-js/stdlib/commit/053eb7a9e7fdca4cb4014fbf2d832c7cc0176407) - **docs:** update namespace table of contents [(#1235)](https://github.com/stdlib-js/stdlib/pull/1235) _(by stdlib-bot, Athan Reines)_
-   [`66a9552`](https://github.com/stdlib-js/stdlib/commit/66a9552307adeddf5d721940938f8d6f492a59b6) - **feat:** add `maybeBroadcastArrays` to namespace _(by Athan Reines)_
-   [`5d0f444`](https://github.com/stdlib-js/stdlib/commit/5d0f444b334e2621c96e187a825d92bf410f8d03) - **feat:** add `ndarray/maybe-broadcast-arrays` _(by Athan Reines)_
-   [`32f45b3`](https://github.com/stdlib-js/stdlib/commit/32f45b31c64957bd6bd2a612eeae35d2a4506a5b) - **feat:** add `broadcastArrays` to namespace _(by Athan Reines)_
-   [`f3b79c9`](https://github.com/stdlib-js/stdlib/commit/f3b79c9696d2db950fb28874e4ca8d2562bd38f7) - **feat:** add `ndarray/broadcast-arrays` _(by Athan Reines)_
-   [`7de0830`](https://github.com/stdlib-js/stdlib/commit/7de08307c48bc60701dd4fab8a7effe7421882f7) - **bench:** fix description _(by Athan Reines)_
-   [`f5242e4`](https://github.com/stdlib-js/stdlib/commit/f5242e4c0c8087451d4851a7873ce35eeddcec8d) - **bench:** fix description _(by Athan Reines)_
-   [`507f951`](https://github.com/stdlib-js/stdlib/commit/507f95109fa161caf41acc5d0fe4dbc7499abfd7) - **refactor:** use accessor to access the input array shape _(by Athan Reines)_
-   [`b97dcf0`](https://github.com/stdlib-js/stdlib/commit/b97dcf02f8b10885152891ba521f3ed72706d397) - **feat:** add `maybeBroadcastArrays` to namespace _(by Athan Reines)_
-   [`74d4f9f`](https://github.com/stdlib-js/stdlib/commit/74d4f9f193420a70ea40fb576d667d582da5cd6f) - **feat:** add `ndarray/base/maybe-broadcast-arrays` _(by Athan Reines)_
-   [`0beacd0`](https://github.com/stdlib-js/stdlib/commit/0beacd0c0007da402d8219c5e7078c7bb1d1ec88) - **docs:** update examples and fix typos _(by Athan Reines)_
-   [`d105983`](https://github.com/stdlib-js/stdlib/commit/d105983b65fd6dbbbf4cf49a6ae00d2d8176fac9) - **docs:** update namespace table of contents [(#1230)](https://github.com/stdlib-js/stdlib/pull/1230) _(by stdlib-bot, Athan Reines)_
-   [`398a2ac`](https://github.com/stdlib-js/stdlib/commit/398a2ac65d2291cf7ea630f3a5665c6395502792) - **docs:** update related packages sections [(#1228)](https://github.com/stdlib-js/stdlib/pull/1228) _(by stdlib-bot)_
-   [`dc5bb62`](https://github.com/stdlib-js/stdlib/commit/dc5bb62c65148f6d6dadb351a2b9d0a26134473d) - **feat:** add `broadcastArrays` to namespace _(by Athan Reines)_
-   [`d47c764`](https://github.com/stdlib-js/stdlib/commit/d47c7648f41c6622489321f7ee36b875acd117f6) - **feat:** add `ndarray/base/broadcast-arrays` _(by Athan Reines)_
-   [`5184bd0`](https://github.com/stdlib-js/stdlib/commit/5184bd0461e8c78f983d4b619a863d93c52c6396) - **docs:** update namespace table of contents [(#1213)](https://github.com/stdlib-js/stdlib/pull/1213) _(by stdlib-bot, Athan Reines)_
-   [`b1e4cca`](https://github.com/stdlib-js/stdlib/commit/b1e4cca30147188064b2275a0242a0334befbcd1) - **feat:** update namespace exports _(by Philipp Burckhardt)_
-   [`783804d`](https://github.com/stdlib-js/stdlib/commit/783804dbc9b3899c5227c5593e0ca1e8a6a9f195) - **feat:** update namespace TypeScript declarations [(#1170)](https://github.com/stdlib-js/stdlib/pull/1170) _(by stdlib-bot, Athan Reines)_
-   [`d575e8b`](https://github.com/stdlib-js/stdlib/commit/d575e8b063a37d90c3178fcff7b425314ae73c98) - **docs:** update related packages sections [(#1167)](https://github.com/stdlib-js/stdlib/pull/1167) _(by stdlib-bot)_
-   [`6ff6caf`](https://github.com/stdlib-js/stdlib/commit/6ff6cafeb4e71cb856ded8e0b42957a627fe617d) - **docs:** update namespace table of contents [(#1162)](https://github.com/stdlib-js/stdlib/pull/1162 ) _(by stdlib-bot)_
-   [`26cf434`](https://github.com/stdlib-js/stdlib/commit/26cf4347b243f1f363273481512e1ffebcb27ad5) - **docs:** update related packages sections [(#1156)](https://github.com/stdlib-js/stdlib/pull/1156) _(by stdlib-bot)_
-   [`2f0cb7e`](https://github.com/stdlib-js/stdlib/commit/2f0cb7ed139b763e65205939511c7cc85b947e64) - **docs:** update related packages sections [(#1154)](https://github.com/stdlib-js/stdlib/pull/1154) _(by stdlib-bot)_
-   [`fca85b7`](https://github.com/stdlib-js/stdlib/commit/fca85b7d10fc3a84033633cfa6034521a6d5aa42) - **feat:** add `ndsliceFrom` to namespace _(by Athan Reines)_
-   [`d0a8bea`](https://github.com/stdlib-js/stdlib/commit/d0a8bea89869e7f72528bae02b7b81ea4430f3f1) - **feat:** add `ndarray/slice-from` _(by Athan Reines)_
-   [`c8241c2`](https://github.com/stdlib-js/stdlib/commit/c8241c254b2ab5e5116f293ad2f8165c38ac9f4e) - **fix:** ensure ability to return an empty slice in strict mode _(by Athan Reines)_
-   [`1f5c1b3`](https://github.com/stdlib-js/stdlib/commit/1f5c1b31400b38d518fac89ba5eadf93e1d4e067) - **docs:** update link and description _(by Athan Reines)_
-   [`e391499`](https://github.com/stdlib-js/stdlib/commit/e3914991ac1b77626f7a10051930f53af0344470) - **feat:** add `ndarrayStride` to namespace _(by Athan Reines)_
-   [`eeb2bdd`](https://github.com/stdlib-js/stdlib/commit/eeb2bddf52087c4de74898de681e090cec03426d) - **feat:** add `ndarray/stride` _(by Athan Reines)_
-   [`654e776`](https://github.com/stdlib-js/stdlib/commit/654e776d259d189482267931abbc4df6f9f544a0) - **refactor:** avoid copying the strides array if possible _(by Athan Reines)_
-   [`4b79950`](https://github.com/stdlib-js/stdlib/commit/4b799504ac2ef9b99526f08f34aba26041f4421a) - **docs:** add note _(by Athan Reines)_
-   [`9f19a74`](https://github.com/stdlib-js/stdlib/commit/9f19a74b5e8907f2925f3bc21f002a260031c564) - **feat:** add `stride` to namespace _(by Athan Reines)_
-   [`b4aa572`](https://github.com/stdlib-js/stdlib/commit/b4aa5729cbf528faac2a81b2bf73d11f9f3ad39f) - **feat:** add `ndarray/base/stride` _(by Athan Reines)_
-   [`57592a3`](https://github.com/stdlib-js/stdlib/commit/57592a33a922a782cf7395fc132260ce6789aa71) - **style:** add missing space _(by Athan Reines)_
-   [`d138eac`](https://github.com/stdlib-js/stdlib/commit/d138eacc068299ac8b928e1f65f6731da68dbcc9) - **feat:** add `ndsliceTo` to namespace _(by Athan Reines)_
-   [`44dcbe6`](https://github.com/stdlib-js/stdlib/commit/44dcbe692ae45e070dcd125a801c0f9db73c2f30) - **feat:** add `ndarray/slice-to` _(by Athan Reines)_
-   [`78a556e`](https://github.com/stdlib-js/stdlib/commit/78a556efa2f1da29eb9081d393f5768ad1518117) - **docs:** update related packages sections [(#1145)](https://github.com/stdlib-js/stdlib/pull/1145) _(by stdlib-bot)_
-   [`34ac72a`](https://github.com/stdlib-js/stdlib/commit/34ac72a3d30bc14b366787a5660c44051d84bec5) - **docs:** document interface and add line break _(by Athan Reines)_
-   [`f3d3f4f`](https://github.com/stdlib-js/stdlib/commit/f3d3f4f4d69804a3f31bdb542abf1aca9f3576d9) - **feat:** add a `factory` method to allow for partial application _(by Athan Reines)_
-   [`ecb0cf1`](https://github.com/stdlib-js/stdlib/commit/ecb0cf1b6dc6374cc27bfc9e74c32a434360dfe1) - **bench:** fix value range _(by Athan Reines)_
-   [`446b4cb`](https://github.com/stdlib-js/stdlib/commit/446b4cbdd8e1e8099fa66e60e5d680a9bb0e3498) - **bench:** fix value range _(by Athan Reines)_
-   [`ca9cb28`](https://github.com/stdlib-js/stdlib/commit/ca9cb280bfa24e713f465838c98328b7aea5a153) - **docs:** ensure notes use consistent grammar _(by Athan Reines)_
-   [`dd80dd0`](https://github.com/stdlib-js/stdlib/commit/dd80dd06ee514621c7cda8acea17c06add946336) - **feat:** add support for `normalize` index mode _(by Athan Reines)_
-   [`08d72b4`](https://github.com/stdlib-js/stdlib/commit/08d72b4a33847fd4ce8da0eca7875eaac118e68c) - **fix:** improve type declarations _(by Athan Reines)_
-   [`12102f1`](https://github.com/stdlib-js/stdlib/commit/12102f1b974064f4c0ca0156e435e9299ad75c68) - **feat:** add support for `normalize` index mode _(by Athan Reines)_
-   [`274da55`](https://github.com/stdlib-js/stdlib/commit/274da55cfd025bbc1f1bf59d5c7e71ed12250ae4) - **feat:** add support for `normalize` index mode _(by Athan Reines)_
-   [`5363916`](https://github.com/stdlib-js/stdlib/commit/5363916b97a8b70622fff6d8663760d3582e4336) - **feat:** add support for `normalize` index mode _(by Athan Reines)_
-   [`8e18e43`](https://github.com/stdlib-js/stdlib/commit/8e18e43bbd0b553e32bd5e8df1d36d4a8cc9d8c3) - **feat:** add support for `normalize` index mode _(by Athan Reines)_
-   [`6ee30cd`](https://github.com/stdlib-js/stdlib/commit/6ee30cdbe8fe3148bf6b0316db4303da154e10c3) - **feat:** document support for `normalize` index mode _(by Athan Reines)_
-   [`4ea3975`](https://github.com/stdlib-js/stdlib/commit/4ea39750d4b9d772deb1b4ee374275e3ee995599) - **feat:** document support for `normalize` index mode _(by Athan Reines)_
-   [`cc475bc`](https://github.com/stdlib-js/stdlib/commit/cc475bc4eb69351b15b231bf42257744e25635cd) - **feat:** document support for `normalize` index mode _(by Athan Reines)_
-   [`55928ab`](https://github.com/stdlib-js/stdlib/commit/55928abe7265b9edf33b2aae02acaabe567ce4b2) - **feat:** document support for `normalize` index mode _(by Athan Reines)_
-   [`9ed4346`](https://github.com/stdlib-js/stdlib/commit/9ed4346eb686d5c3d95467dfd8db4a6f5ef5fb6b) - **feat:** document support for `normalize` index mode _(by Athan Reines)_
-   [`5c9d067`](https://github.com/stdlib-js/stdlib/commit/5c9d067cfaf35e20ff0dde4943f9e75a9ceb6037) - **feat:** add tests and update docs for `normalize` index mode support _(by Athan Reines)_
-   [`a7d2960`](https://github.com/stdlib-js/stdlib/commit/a7d2960bebae832e80d61cadeb2a1b6d719f0db1) - **feat:** add support for returning a normalized index _(by Athan Reines)_
-   [`4f15a40`](https://github.com/stdlib-js/stdlib/commit/4f15a4060127c61a00f7ebb395afadee3ecf7736) - **test:** add tests to ensure support for `normalize` index mode _(by Athan Reines)_
-   [`2d7299c`](https://github.com/stdlib-js/stdlib/commit/2d7299c9dd91a44022ae26513a40658105c7ae1b) - **docs:** document support for `normalize` index mode _(by Athan Reines)_
-   [`8a27986`](https://github.com/stdlib-js/stdlib/commit/8a279869a4a7c154d239f4e7af037833350e208f) - **feat:** add support for `normalize` index mode _(by Athan Reines)_
-   [`dffeaf2`](https://github.com/stdlib-js/stdlib/commit/dffeaf27e1c892ddb13dc581a1525abfa9b0a8ff) - **refactor:** use array contains utility and add support for `normalize` index mode _(by Athan Reines)_
-   [`272081f`](https://github.com/stdlib-js/stdlib/commit/272081ff11f0b57f3d83f61abc409dbc3aa74821) - **feat:** add support for a `normalize` index mode _(by Athan Reines)_
-   [`30e3541`](https://github.com/stdlib-js/stdlib/commit/30e35413446e1f46eb385bb811db2297bfc66bb0) - **refactor:** update require path _(by Athan Reines)_
-   [`f87e2ee`](https://github.com/stdlib-js/stdlib/commit/f87e2eecc0cb47d8ad15f63dc0d94405e040ac2f) - **refactor:** update require path _(by Athan Reines)_
-   [`def989d`](https://github.com/stdlib-js/stdlib/commit/def989d20c35d4cb0834e91324177abc8f522626) - **fix:** resolve type declaration typo by removing stray lint directive _(by Philipp Burckhardt)_
-   [`f204b3f`](https://github.com/stdlib-js/stdlib/commit/f204b3fd61259968e39e91aa3579df62c6fda2ca) - **fix:** resolve type declaration typo by removing stray lint directive [(#1133)](https://github.com/stdlib-js/stdlib/pull/1133) _(by Daniel Killenberger)_
-   [`bcb4079`](https://github.com/stdlib-js/stdlib/commit/bcb4079adf3e31d33d28db5dff21558c9e6bd5be) - **build:** remove and replace tslint directives _(by Philipp Burckhardt)_
-   [`23114c6`](https://github.com/stdlib-js/stdlib/commit/23114c65f67ea8c17fc835e280408c39544dfa76) - **build:** remove tslint directives _(by Philipp Burckhardt)_
-   [`6a9cc0e`](https://github.com/stdlib-js/stdlib/commit/6a9cc0e47fa5783053f8fd2895ea76f5deea0829) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`5497c40`](https://github.com/stdlib-js/stdlib/commit/5497c40ce46dfa7c4de64d15526ba794446487e2) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`b496b72`](https://github.com/stdlib-js/stdlib/commit/b496b72595355b5a794c940bd7f81ea5223b91bd) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`9502ed2`](https://github.com/stdlib-js/stdlib/commit/9502ed27e2853e312c556a48bdd7775095e66709) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`46d049b`](https://github.com/stdlib-js/stdlib/commit/46d049b5d38f9ef6e426d6a517ac8925c94d7642) - **build:** replace tslint directive _(by Philipp Burckhardt)_
-   [`de93ae0`](https://github.com/stdlib-js/stdlib/commit/de93ae01f1d5e234696e02b9e778d3d71515f5b7) - **build:** remove tslint directives _(by Philipp Burckhardt)_
-   [`6134859`](https://github.com/stdlib-js/stdlib/commit/61348590284d468ea52a07c51a68219407588757) - **fix:** flatten nested arrays in (co)lexicographic order _(by Athan Reines)_
-   [`d9952f2`](https://github.com/stdlib-js/stdlib/commit/d9952f2a25042570dfe5b20a2dacc4a07cec81c4) - **feat:** update namespace TypeScript declarations [(#1128)](https://github.com/stdlib-js/stdlib/pull/1128) _(by stdlib-bot, Athan Reines)_
-   [`2ee04a1`](https://github.com/stdlib-js/stdlib/commit/2ee04a1a56367b9663698aa0d01c10dca8d716df) - **docs:** update namespace ToCs _(by Athan Reines)_
-   [`6b34523`](https://github.com/stdlib-js/stdlib/commit/6b3452322174342479d6c8b3277c3efee65d4cc0) - **docs:** update links _(by Athan Reines)_
-   [`6c6d8bd`](https://github.com/stdlib-js/stdlib/commit/6c6d8bdd9de3d0b1e0c2cdaa56d677166b5434bd) - **docs:** update links _(by Athan Reines)_
-   [`8c8e3d1`](https://github.com/stdlib-js/stdlib/commit/8c8e3d15f6698c81c75fc94fa10a7e2b9fb8b5d9) - **docs:** update links _(by Athan Reines)_
-   [`ba92c62`](https://github.com/stdlib-js/stdlib/commit/ba92c62429e3f7165f526c72ad37824283b459d7) - **fix:** remove related section _(by Athan Reines)_
-   [`1e55c4b`](https://github.com/stdlib-js/stdlib/commit/1e55c4be392d4453a136bed034653452986821d7) - **docs:** remove related packages _(by Athan Reines)_
-   [`e3a8985`](https://github.com/stdlib-js/stdlib/commit/e3a898537dc0ff2e08c24fbb5a6e58c6394fcd0c) - **fix:** move links _(by Athan Reines)_
-   [`8fccaaa`](https://github.com/stdlib-js/stdlib/commit/8fccaaa1d2ce14f2ee512f0ea307b53f9bd16211) - **fix:** move links _(by Athan Reines)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 3 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Daniel Killenberger
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.1">

## 0.1.1 (2023-11-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2023-11-08)

<section class="features">

### Features

-   [`b01d709`](https://github.com/stdlib-js/stdlib/commit/b01d7098eca0cb303d820723d45e8c3e9828a944) - add `nditerMatrixEntries` to namespace
-   [`5f80a15`](https://github.com/stdlib-js/stdlib/commit/5f80a15dcb950ca672331f0fc276b10bc7c06105) - add `ndarray/iter/matrix-entries`
-   [`7685072`](https://github.com/stdlib-js/stdlib/commit/7685072aff78337a4ba796cb1ac4a6f5eb9d6a4d) - add `nditerColumnEntries` to namespace
-   [`aeccc0d`](https://github.com/stdlib-js/stdlib/commit/aeccc0da93a0cd2ad37e8e8bb69494e8453b068e) - add `ndarray/iter/column-entries`
-   [`b96a9a2`](https://github.com/stdlib-js/stdlib/commit/b96a9a24e8028d366f5435b793cd285a3565e008) - add `nditerRowEntries` to namespace
-   [`344aa9e`](https://github.com/stdlib-js/stdlib/commit/344aa9e386486ee8b5af3edd2bd788db19f338e1) - add `ndarray/iter/row-entries`
-   [`29d99d7`](https://github.com/stdlib-js/stdlib/commit/29d99d75414e9559ce2938cc19e4bc13af1d4968) - add `nditerMatrices` to namespace
-   [`88a673c`](https://github.com/stdlib-js/stdlib/commit/88a673c7ed8f97ab14df8f26c60211f634994108) - add `ndarray/iter/matrices`
-   [`7faffe3`](https://github.com/stdlib-js/stdlib/commit/7faffe325bbf186b14c3dfef621e9d4cc56b47ff) - update namespace TypeScript declarations [(#1122)](https://github.com/stdlib-js/stdlib/pull/1122)
-   [`c54dc22`](https://github.com/stdlib-js/stdlib/commit/c54dc2221daaeb94f148dd042f68f28e27afee34) - add `ndsliceDimensionFrom`
-   [`aeab98d`](https://github.com/stdlib-js/stdlib/commit/aeab98dc6f81a6266e0c2d61645f2b85850d263f) - add `ndarray/slice-dimension-from`
-   [`1b0fc06`](https://github.com/stdlib-js/stdlib/commit/1b0fc06ec87f77a925ec0881f3aeda270759be14) - add `ndsliceDimensionTo` to namespace
-   [`f9774e0`](https://github.com/stdlib-js/stdlib/commit/f9774e088c9d5e471a3bd8379b913561a8d7c64c) - add `ndarray/slice-dimension-to`
-   [`d90228a`](https://github.com/stdlib-js/stdlib/commit/d90228a01f71e0b0a9e443377e711549040ecf31) - add `sliceDimensionFrom` to namespace
-   [`de5ef5e`](https://github.com/stdlib-js/stdlib/commit/de5ef5e1b15d235a28570f92fb5c12b1958227b5) - add `ndarray/base/slice-dimension-from`
-   [`229ab6e`](https://github.com/stdlib-js/stdlib/commit/229ab6efd7b1b93991b78a9399d071e23522e633) - add `sliceDimensionTo` to namespace
-   [`3eb7c44`](https://github.com/stdlib-js/stdlib/commit/3eb7c445c25a352075cd32b826ec399fdb8f2775) - add `ndarray/base/slice-dimension-to`
-   [`67592b8`](https://github.com/stdlib-js/stdlib/commit/67592b82b088e4b8516f4f5e210368c96cbb4c11) - add `normalizeIndex` to namespace
-   [`512c8a8`](https://github.com/stdlib-js/stdlib/commit/512c8a8f75a158a42f9ea9113bda929e0c28519e) - add `ndarray/base/normalize-index`
-   [`a41ecbd`](https://github.com/stdlib-js/stdlib/commit/a41ecbd20541d1f60bc30db109b2599021cc4e47) - add `sliceFrom` to namespace
-   [`7f80a7c`](https://github.com/stdlib-js/stdlib/commit/7f80a7cdf828e50f98b963df45b2c9262c501a14) - add `ndarray/base/slice-from`
-   [`54401ac`](https://github.com/stdlib-js/stdlib/commit/54401acffc828b45fbe3cabe6b17f305cb4170b0) - add `sliceTo` to namespace
-   [`4da3db2`](https://github.com/stdlib-js/stdlib/commit/4da3db265d7a7ab8dd6e91eb55d3ab393a2789f3) - add `ndarray/base/slice-to`
-   [`2934e57`](https://github.com/stdlib-js/stdlib/commit/2934e576d314c60fc6198228d33282a1ab4f76c1) - add `flipud` to namespace
-   [`316273f`](https://github.com/stdlib-js/stdlib/commit/316273feed1a28304e7e4a1612831e257fc6e9e2) - add `ndarray/base/flipud`
-   [`013beaa`](https://github.com/stdlib-js/stdlib/commit/013beaa9f51f64fb56a25ab95dc85a0f849dc1ad) - add `fliplr` to namespace
-   [`bb9e0a4`](https://github.com/stdlib-js/stdlib/commit/bb9e0a4dc183c68ffd21fecc1130cb4bac303597) - add `ndarray/base/fliplr`
-   [`b390e0b`](https://github.com/stdlib-js/stdlib/commit/b390e0bdfc5f184568b70ddd3d9b4a9cd92dbf9e) - add `reverseDimension` to namespace
-   [`86f5a89`](https://github.com/stdlib-js/stdlib/commit/86f5a894a141d677a19ee54e1263dacb165a177c) - add `ndarray/base/reverse-dimension`
-   [`be83095`](https://github.com/stdlib-js/stdlib/commit/be83095aaf7d0dec724ac1d42135459f33ca38af) - add `reverse` to namespace
-   [`aff949b`](https://github.com/stdlib-js/stdlib/commit/aff949b5c2ee01b9aef69e471c735691b27ec370) - add `ndarray/base/reverse`
-   [`aabbb4e`](https://github.com/stdlib-js/stdlib/commit/aabbb4eaff80556d2320d75cf9520f5b01352e50) - add loop functions for downcasting floating-point dtypes
-   [`733ee49`](https://github.com/stdlib-js/stdlib/commit/733ee4954b08c24007460390d688fe86bb1e8fae) - add support for a `mostly-safe` casting mode
-   [`1aefe83`](https://github.com/stdlib-js/stdlib/commit/1aefe83e90f109989a001e85ca25ed278a7c3a50) - add `isMostlySafeDataTypeCast` to namespace
-   [`a8290c4`](https://github.com/stdlib-js/stdlib/commit/a8290c4059e1aa16ed2388a02c5637e58659ae01) - add `ndarray/base/assert/is-mostly-safe-data-type-cast`
-   [`12ee2c9`](https://github.com/stdlib-js/stdlib/commit/12ee2c9e8cd35134cc91dd32dd609144e76b8686) - add `mostly-safe` casting mode
-   [`1ee8ca1`](https://github.com/stdlib-js/stdlib/commit/1ee8ca150bc67b905084fe89d20f6102ed823794) - add `ndarrayMostlySafeCasts` to namespace
-   [`eff3cdd`](https://github.com/stdlib-js/stdlib/commit/eff3cdd2245ee7c9265d38f2d31b49bc7f4400d8) - add `ndarray/mostly-safe-casts`
-   [`f4cb44c`](https://github.com/stdlib-js/stdlib/commit/f4cb44c4a2f34211b7f53aa1e7e49e564445268b) - add `assign` to namespace
-   [`c28a16e`](https://github.com/stdlib-js/stdlib/commit/c28a16e50e84bc0fb8dd16b644f83b60248fe3b7) - add `ndarray/base/assign`
-   [`b5c4543`](https://github.com/stdlib-js/stdlib/commit/b5c454313c1f2cce40a913f889093410608246bf) - add `ndsliceDimension` to namespace
-   [`2fd5a3a`](https://github.com/stdlib-js/stdlib/commit/2fd5a3a25229f47a859fd86f5f4a8311153c2618) - add `ndarray/slice-dimension`
-   [`b985417`](https://github.com/stdlib-js/stdlib/commit/b9854176622b79eb7338247ac9d77ec0d22dc3a7) - add `data` to namespace
-   [`0786d6c`](https://github.com/stdlib-js/stdlib/commit/0786d6c0bc1087b5748b42632c6b8efebcb147ad) - add `ndarray/base/data-buffer`
-   [`3eeff0a`](https://github.com/stdlib-js/stdlib/commit/3eeff0a0843cbe3c94c814def9f26b5caa4ed429) - add `ndarrayDataBuffer` to namespace
-   [`a2b2082`](https://github.com/stdlib-js/stdlib/commit/a2b208201a324c5efea72831cc35da60fe560583) - add `ndarray/data-buffer`
-   [`3a2e182`](https://github.com/stdlib-js/stdlib/commit/3a2e182a27fd4d6ca7d5b518cf24570c273a2556) - add `order` to namespace
-   [`857a8c7`](https://github.com/stdlib-js/stdlib/commit/857a8c79fd6099e8a34cec07d9b6c89a8e29e77f) - add `ndarray/base/order`
-   [`6cd4e38`](https://github.com/stdlib-js/stdlib/commit/6cd4e38150c7b040fa6266f71113b35944896167) - rename aliases
-   [`b38f7f8`](https://github.com/stdlib-js/stdlib/commit/b38f7f89759f2f8577c1184a9b0cd71d412db8a2) - add `ndorder` to namespace
-   [`819f02e`](https://github.com/stdlib-js/stdlib/commit/819f02e21e7481d3a43265cb61e9aa1a0d2fd406) - add `ndarray/order`
-   [`88e5849`](https://github.com/stdlib-js/stdlib/commit/88e58498365a51ba56218c74a4767e89eb5061cc) - add `dtype` to namespace
-   [`9d9b5ca`](https://github.com/stdlib-js/stdlib/commit/9d9b5ca04c251db89351dabfd1d3868fdee22fd2) - add `ndarray/base/dtype`
-   [`a0baf19`](https://github.com/stdlib-js/stdlib/commit/a0baf191ee0dd9c4fa49229ced25c00cd25ca4a9) - add `ndarrayDataType` to namespace
-   [`29df3cf`](https://github.com/stdlib-js/stdlib/commit/29df3cf36888a96512dfade51adf0e3dde320166) - add `ndarray/dtype`
-   [`ed14448`](https://github.com/stdlib-js/stdlib/commit/ed1444886a2b28f68d09d313c7fe550be337d2b4) - add `sliceDimension` to namespace
-   [`5ca2f0e`](https://github.com/stdlib-js/stdlib/commit/5ca2f0e339d3580058c55d401045f8e66caaf543) - add `ndarray/base/slice-dimension`
-   [`b6571b2`](https://github.com/stdlib-js/stdlib/commit/b6571b2e436559d99e92767a95e95588857205c8) - add `strides` to namespace
-   [`5a0c235`](https://github.com/stdlib-js/stdlib/commit/5a0c23554e53b29fe6c36148c351699dfefe4ea7) - add `ndarray/base/strides`
-   [`6eb1720`](https://github.com/stdlib-js/stdlib/commit/6eb1720344be2cc2e1ac46ae1aef501edc0dc4a2) - add `ndstrides` to namespace
-   [`1407845`](https://github.com/stdlib-js/stdlib/commit/1407845fab9107bcab1834c0017c6424e6accccd) - add `ndarray/strides`
-   [`ed378b7`](https://github.com/stdlib-js/stdlib/commit/ed378b72c05992f0473dc5891dc4664773949148) - add `shape` to namespace
-   [`7a6cc2b`](https://github.com/stdlib-js/stdlib/commit/7a6cc2b58a83de238126dc3e899d663b5939167b) - add `ndarray/base/shape`
-   [`482bd69`](https://github.com/stdlib-js/stdlib/commit/482bd6970166f88f832e4d0e241b2fc1d0d780ea) - add `ndshape` to namespace
-   [`b76d481`](https://github.com/stdlib-js/stdlib/commit/b76d48151d39b4db1ec0440da235b0f9c042c675) - add `ndarray/shape`
-   [`0f8bc08`](https://github.com/stdlib-js/stdlib/commit/0f8bc0882a61b2c54219f37e6d2cb80c50985194) - add `offset` to namespace
-   [`08dd5cd`](https://github.com/stdlib-js/stdlib/commit/08dd5cdbbfb2370bc88cf0e223a1371473243c09) - add `ndarray/base/offset`
-   [`e20c23e`](https://github.com/stdlib-js/stdlib/commit/e20c23e36bdb2904b2aa51a47a5cd674bdc377d0) - add `ndoffset` to namespace
-   [`6e284c2`](https://github.com/stdlib-js/stdlib/commit/6e284c28a7e00043ffa90077ede849ad3bdb9272) - add `ndarray/offset`
-   [`6b48944`](https://github.com/stdlib-js/stdlib/commit/6b48944663c08f64956469340e8561704d9923f8) - add `ndims` to namespace
-   [`dd72b0f`](https://github.com/stdlib-js/stdlib/commit/dd72b0f28dc570151a855a31c9c831fe86f91169) - add `ndarray/base/ndims`
-   [`94b7c2d`](https://github.com/stdlib-js/stdlib/commit/94b7c2da42e0d782ccd380503ec6770a0c671822) - add `ndims` to namespace
-   [`e3e6b60`](https://github.com/stdlib-js/stdlib/commit/e3e6b60e161766128d601efc49aa73b21c4ebe54) - add `ndarray/ndims`
-   [`3514d7d`](https://github.com/stdlib-js/stdlib/commit/3514d7d812aaad71eaaf60dd570bf460758319f2) - add `numel` to namespace
-   [`657947f`](https://github.com/stdlib-js/stdlib/commit/657947fab94fc9e62005afe17406b1d39c5a3bfa) - add `ndarray/numel`
-   [`3e3d62e`](https://github.com/stdlib-js/stdlib/commit/3e3d62e3b7dd32fce3cb16ae1457729fdbecdaf7) - add `maybeBroadcastArray` to namespace
-   [`e96df4a`](https://github.com/stdlib-js/stdlib/commit/e96df4adf3598d2453ab869cec535971d4187c20) - add `ndarray/maybe-broadcast-array`
-   [`b45eb8f`](https://github.com/stdlib-js/stdlib/commit/b45eb8f83d224bea7e4bc063535ddb7962964872) - add `nditerValues` to namespace
-   [`3cc2fdb`](https://github.com/stdlib-js/stdlib/commit/3cc2fdb3b4ba4b60fb52139dc3ffbef267ecfeec) - add `ndarray/iter/values`
-   [`665ce24`](https://github.com/stdlib-js/stdlib/commit/665ce24b77631e05ab7f1788c5777e2fc7e7cca0) - add `nditerEntries` to namespace
-   [`6cd1bad`](https://github.com/stdlib-js/stdlib/commit/6cd1badeb9fff42ccb03486ccf7d6c0b53d03350) - add `ndarray/iter/entries`
-   [`49e1d21`](https://github.com/stdlib-js/stdlib/commit/49e1d216375e904a5448da4bf414a3261e1f68ba) - add `nextCartesianIndex` to namespace
-   [`b8de2da`](https://github.com/stdlib-js/stdlib/commit/b8de2dab6ca473794f646945254f97c839fc31af) - add `ndarray/base/next-cartesian-index`
-   [`5c7312f`](https://github.com/stdlib-js/stdlib/commit/5c7312f1de2a2e5b6c10c4c4e1c76e7cec8d1620) - add `nditerIndices` to namespace
-   [`613fb18`](https://github.com/stdlib-js/stdlib/commit/613fb18c3890649335378f7b235a5f06e96860eb) - add `ndarray/iter/indices`
-   [`9759a2c`](https://github.com/stdlib-js/stdlib/commit/9759a2c124154866e00bcba3c19647e45079ce56) - add `broadcastArray` to namespace
-   [`6d0da66`](https://github.com/stdlib-js/stdlib/commit/6d0da668d0d69bfe1a7fdceeceae05b52eada5c1) - add `ndarray/broadcast-array`
-   [`474e7e4`](https://github.com/stdlib-js/stdlib/commit/474e7e4fb2a15bfc8e9e719692b94044d25a7365) - add `nditer2arrayEach` to namespace
-   [`19af262`](https://github.com/stdlib-js/stdlib/commit/19af262e0319ea748c0300abfb363fb4561571a6) - add `ndarray/iter/to-array-each`
-   [`9c23309`](https://github.com/stdlib-js/stdlib/commit/9c233099b1cb3304b0158a52e103b01b262fb683) - add `nditerColumns` to namespace
-   [`8aec891`](https://github.com/stdlib-js/stdlib/commit/8aec8914b2435090b1b466bcdd5820b158da94ef) - add `ndarray/iter/columns`
-   [`fdebad4`](https://github.com/stdlib-js/stdlib/commit/fdebad409c163e0358421db3705d37768c8bca32) - add `iter` to namespace
-   [`43b42fe`](https://github.com/stdlib-js/stdlib/commit/43b42fe596c9b01fb19d3dd710ef71dfdc738510) - add `ndarray/iter` namespace
-   [`fda2bf6`](https://github.com/stdlib-js/stdlib/commit/fda2bf6c22937a44b2e17949b437d5bbec08708c) - add `ndarray/iter/rows`
-   [`6d9677a`](https://github.com/stdlib-js/stdlib/commit/6d9677a1d879fd369ad1145d43b3334659c5d10f) - add `ndsliceAssign` to namespace
-   [`d73d723`](https://github.com/stdlib-js/stdlib/commit/d73d72364028ed44ed35409292c3357399750db8) - add `ndarray/slice-assign`
-   [`212c1fa`](https://github.com/stdlib-js/stdlib/commit/212c1fa13fd177b87d0ddfa4e70d411e587d5560) - add `sliceAssign` to namespace
-   [`54858d0`](https://github.com/stdlib-js/stdlib/commit/54858d0033107586ec0b0b823019e75548664bd4) - add support for slice assignment and refactor index expression handling
-   [`c90e739`](https://github.com/stdlib-js/stdlib/commit/c90e7393fb2abf6d563581c2e47e8fe707b4cc33) - add `ndarray/base/slice-assign`
-   [`48cb9aa`](https://github.com/stdlib-js/stdlib/commit/48cb9aabdfbeb58af82ad69ebf0754e2802797fd) - add support for returning a mutable ndarray view
-   [`c3ff11f`](https://github.com/stdlib-js/stdlib/commit/c3ff11f96e30d608107ed1c7034792b40adc4ca0) - add `FancyArray` to namespace
-   [`c26a733`](https://github.com/stdlib-js/stdlib/commit/c26a7337fcc5c1d1c50d492d6ea362d7bc360810) - add `ndslice` to namespace
-   [`afda5bd`](https://github.com/stdlib-js/stdlib/commit/afda5bdedf10cc899794385201b356cf45e90334) - add `ndarray/slice`
-   [`15373b4`](https://github.com/stdlib-js/stdlib/commit/15373b4bc5df65314a0fffe20184429f7ad29616) - add `slice` to namespace
-   [`37ddf6d`](https://github.com/stdlib-js/stdlib/commit/37ddf6d4d84a64c83743a3e18863ad5ea8fd0d6f) - add `ndarray/base/slice`
-   [`d64f3c7`](https://github.com/stdlib-js/stdlib/commit/d64f3c7831c6490eae291c9de253dfc763052fbb) - add TypeScript declarations and add REPL help
-   [`4433c86`](https://github.com/stdlib-js/stdlib/commit/4433c8677f64ffe451f267484367d3d9f27e32f5) - add `ndarray/fancy`
-   [`9b8ad73`](https://github.com/stdlib-js/stdlib/commit/9b8ad73643ef01a8382e65c668b6a39c01be06a1) - convert declaration to generic to provide additional type information
-   [`7ae5741`](https://github.com/stdlib-js/stdlib/commit/7ae574143c9716c82cea6cbf839a20b70a9cdfe0) - update minimum TypeScript version
-   [`015ff99`](https://github.com/stdlib-js/stdlib/commit/015ff99285585b1a9267a8ad3f8c856e64742dfd) - increase minimum TypeScript version
-   [`98c37fa`](https://github.com/stdlib-js/stdlib/commit/98c37fa381ef03c24703d76a5b0be4f95727243c) - add `unaryOutputDataType` to namespace
-   [`eec20f6`](https://github.com/stdlib-js/stdlib/commit/eec20f6aba797b451addbf452384c2c4f2ff1add) - add `ndarray/base/unary-output-dtype`
-   [`1e78f7b`](https://github.com/stdlib-js/stdlib/commit/1e78f7b05c30245bd7ae22991ee021ae38a90a53) - rename `isIntegralDataType` to `isIntegerDataType`
-   [`d45a05b`](https://github.com/stdlib-js/stdlib/commit/d45a05b03973bf5b6a5e97cb4bc8c0aba3a68a12) - rename `integral` to `integer`
-   [`d96fdc9`](https://github.com/stdlib-js/stdlib/commit/d96fdc905898b96fffcc8ab210ad4b4d6c700565) - add `ndarray/base/assert/is-integer-data-type`
-   [`3d64252`](https://github.com/stdlib-js/stdlib/commit/3d64252e8c076e22298c987fc7237fcaae81023d) - add `default` policy
-   [`d0eb2cf`](https://github.com/stdlib-js/stdlib/commit/d0eb2cf2a86e9c9002b3b78218297f3aa57a5ff5) - add `isRealDataType` to namespace
-   [`889da69`](https://github.com/stdlib-js/stdlib/commit/889da694559f4b0da7670277001dc2414e55edd9) - add `ndarray/base/assert/is-real-data-type`
-   [`1127626`](https://github.com/stdlib-js/stdlib/commit/11276264fde9fc31a2143a1f64db050046bb6085) - add `real` policy
-   [`bd1017d`](https://github.com/stdlib-js/stdlib/commit/bd1017ddb8dd6fe552675221570186440cdbb4f5) - add `numeric` and `real` dtype defaults
-   [`03effb2`](https://github.com/stdlib-js/stdlib/commit/03effb27ed971c369883a650dd3f8d079a2acab1) - add `real` data type kind
-   [`901dc93`](https://github.com/stdlib-js/stdlib/commit/901dc93c3954e048073b711818553f2a065476f1) - add `isNumericDataType` to namespace
-   [`c326c3f`](https://github.com/stdlib-js/stdlib/commit/c326c3fe89ba54c362395aa53e442ec70a2ad69d) - add `ndarray/base/assert/is-numeric-data-type`
-   [`d3d2708`](https://github.com/stdlib-js/stdlib/commit/d3d2708eb6919b2eace1fb6f0fa06afac138f117) - add `isComplexFloatingPointDataType` to namespace
-   [`7b0d1b0`](https://github.com/stdlib-js/stdlib/commit/7b0d1b09616c4d92e0733564ef3c8b420a9ddb4f) - add `ndarray/base/assert/is-complex-floating-point-data-type`
-   [`088f3e9`](https://github.com/stdlib-js/stdlib/commit/088f3e9fea4a7090b1c1c09765d264acc832094b) - add `isRealFloatingPointDataType` to namespace
-   [`41d3972`](https://github.com/stdlib-js/stdlib/commit/41d3972e82c51bdd6522708d9446fce378e30c8a) - add `ndarray/base/assert/is-real-floating-point-data-type`
-   [`61a6fee`](https://github.com/stdlib-js/stdlib/commit/61a6feec47761cf559d455264a6908a1f4ac545e) - add `isFloatingPointDataType` to namespace
-   [`31ad686`](https://github.com/stdlib-js/stdlib/commit/31ad686cf56d70e9cd1d24043330eb3f4a688684) - add `ndarray/base/assert/is-floating-point-data-type`
-   [`f1b2025`](https://github.com/stdlib-js/stdlib/commit/f1b20259563e3e94ef269e3c98cec028af4e87ae) - add `isIntegralDataType` to namespace
-   [`e2f9bb3`](https://github.com/stdlib-js/stdlib/commit/e2f9bb3c9d922cddeb3bbdac52744c46f4fa6186) - add `ndarray/base/assert/is-integral-data-type`
-   [`74d366e`](https://github.com/stdlib-js/stdlib/commit/74d366e11957a3016839fa6836a021f49e2d4337) - add `isUnsignedIntegerDataType` to namespace
-   [`f2fd134`](https://github.com/stdlib-js/stdlib/commit/f2fd1344eee163ede1839e2be9a537be2d4ec240) - add `ndarray/base/assert/is-unsigned-integer-data-type`
-   [`35dc02a`](https://github.com/stdlib-js/stdlib/commit/35dc02a0c40af961cfe20e14e4ceddaa4012bc4d) - add `isSignedIntegerDataType` to namespace
-   [`063b647`](https://github.com/stdlib-js/stdlib/commit/063b6475df8c93d7b199e77b28325928e960e18b) - add `ndarray/base/assert/is-signed-integer-data-type`
-   [`99146bb`](https://github.com/stdlib-js/stdlib/commit/99146bb9777c1c042d95f68494c9fb4f9377e651) - add support for returning a subset of data types
-   [`9363dc3`](https://github.com/stdlib-js/stdlib/commit/9363dc3376fcb9ba18d181716fae8fbb731771bd) - add `get` method for retrieving a single default setting
-   [`3556d4e`](https://github.com/stdlib-js/stdlib/commit/3556d4e588a0840c788c02b357a7b8d87e575f78) - add `defaults` to namespace
-   [`35de20d`](https://github.com/stdlib-js/stdlib/commit/35de20d9359f2497eb0527c7cd99778dd7bff038) - add `ndarray/defaults`
-   [`6ca0ecb`](https://github.com/stdlib-js/stdlib/commit/6ca0ecb07f89d0ff6041ac2d2cb4a91cdad0059d) - add policy APIs to namespace
-   [`c0d63fe`](https://github.com/stdlib-js/stdlib/commit/c0d63fe91fe1de62e13334ade3bb157aa3ccdb4a) - add `ndarray/base/output-policy-resolve-enum`
-   [`375a3e8`](https://github.com/stdlib-js/stdlib/commit/375a3e851b300eb1b936520f43e6d303c253ba26) - add `ndarray/base/output-policy-resolve-str`
-   [`144d739`](https://github.com/stdlib-js/stdlib/commit/144d7393381f2430219962e39287792bf69374b8) - add `ndarray/base/output-policy-enum2str`
-   [`66e4d33`](https://github.com/stdlib-js/stdlib/commit/66e4d331999220774c45c093900470e88fb6953a) - add `ndarray/base/output-policy-str2enum`
-   [`a3a7a45`](https://github.com/stdlib-js/stdlib/commit/a3a7a4579edeb83503df22604e0ee47b60184ad3) - add `ndarrayOutputDataTypePolicies` to namespace
-   [`5954cd5`](https://github.com/stdlib-js/stdlib/commit/5954cd5b913c6d3b2d05c0bb07b607c885d6e5af) - add `ndarray/output-dtype-policies`
-   [`00b4630`](https://github.com/stdlib-js/stdlib/commit/00b46302fa85b4a133c2b93d13ac4cedd427bc11) - add `emptyLike` to namespace
-   [`9f1c2f3`](https://github.com/stdlib-js/stdlib/commit/9f1c2f30fd1fc23c8159c2d8df5df0f14b679ce8) - add `ndarray/base/empty-like`
-   [`33e76ef`](https://github.com/stdlib-js/stdlib/commit/33e76efad5564bbd2455f492c34b04a4fbfc8988) - add `empty` to namespace
-   [`c593502`](https://github.com/stdlib-js/stdlib/commit/c593502093613634a80bdb6c6806b8d2477d17d4) - add `ndarray/base/empty`
-   [`3da30d7`](https://github.com/stdlib-js/stdlib/commit/3da30d74baf9e5ee13c299cf33a767fd071f1694) - add `ndemptyLike` to namespace
-   [`561a9ea`](https://github.com/stdlib-js/stdlib/commit/561a9ea36c1300678da980b4740f78d71a49c0ba) - add `ndarray/empty-like`
-   [`8306cb9`](https://github.com/stdlib-js/stdlib/commit/8306cb9fedf86eb1d090149e4beed3d23fdee4b0) - add `ndempty` to namespace
-   [`910fed5`](https://github.com/stdlib-js/stdlib/commit/910fed5f346f7d5ac2d94a41e50c9eff2219518e) - add `ndarray/empty`
-   [`e618407`](https://github.com/stdlib-js/stdlib/commit/e618407f673288e8aa303b5db6bd316c6f130762) - add support for additional ndarray constructor options
-   [`78cb6e3`](https://github.com/stdlib-js/stdlib/commit/78cb6e35c41caff418a7dde7759a311dd35bb407) - add support for additional ndarray constructor options
-   [`f07f1ce`](https://github.com/stdlib-js/stdlib/commit/f07f1cedbfa64e81f21fcea8bb4e7ccbc67bde35) - add ndarray option support to `ndarray/from-scalar`
-   [`171fc57`](https://github.com/stdlib-js/stdlib/commit/171fc571b800ceb803d7d925cd871fc9bbcd7e8c) - add support for providing `order` argument
-   [`0661629`](https://github.com/stdlib-js/stdlib/commit/06616293c16e65f85a2b9b72fc9e036e20cff6ab) - add `broadcastScalar` to namespace
-   [`efe7c22`](https://github.com/stdlib-js/stdlib/commit/efe7c226d5fb5ac7fb0c36dec4b5925d4484ee43) - add `ndarray/base/broadcast-scalar`
-   [`1c450ba`](https://github.com/stdlib-js/stdlib/commit/1c450ba6f265f5160dd66a0638efcc8899fc119a) - add `ndarray2array` to namespace
-   [`cf7c497`](https://github.com/stdlib-js/stdlib/commit/cf7c4978afd11bd988e8bb9cd2d138df357997e2) - add `ndarray/to-array`
-   [`9800cc4`](https://github.com/stdlib-js/stdlib/commit/9800cc4f8df8d96db8bac00b51ae1491fa579666) - add `nullary` to namespace
-   [`28c87ca`](https://github.com/stdlib-js/stdlib/commit/28c87ca422d9953a5d5ee583e904b24d66e59682) - add `ndarray/base/nullary`
-   [`4e94bf0`](https://github.com/stdlib-js/stdlib/commit/4e94bf079c6677f10e5ea1f4eaca93dc52dac8f3) - add `binaryLoopOrder` to namespace
-   [`d151153`](https://github.com/stdlib-js/stdlib/commit/d151153ac4aced58a04e795607000b7138feb05d) - add `ndarray/base/binary-loop-interchange-order`
-   [`0ac8825`](https://github.com/stdlib-js/stdlib/commit/0ac88258a1b720982b47661c5ddeb5a932cf56d4) - add `binaryBlockSize` to namespace
-   [`2600d28`](https://github.com/stdlib-js/stdlib/commit/2600d28341fe75b74e3ab7c02779ee856d0d53ad) - add `ndarray/base/binary-tiling-block-size`
-   [`e8775fc`](https://github.com/stdlib-js/stdlib/commit/e8775fcbe3617b9013bd1cea74d7f70aa2669ab4) - update namespace TypeScript declarations [(#951)](https://github.com/stdlib-js/stdlib/pull/951)
-   [`6b7c54d`](https://github.com/stdlib-js/stdlib/commit/6b7c54dd2aa970a48a5f73d89c160c7ab6b6ba28) - add `nullaryLoopOrder` to namespace
-   [`45b2ba9`](https://github.com/stdlib-js/stdlib/commit/45b2ba9a82ac496a9c00c697839453cd2aef285a) - add `@stdlib/ndarray/base/nullary-loop-interchange-order`
-   [`760a0a1`](https://github.com/stdlib-js/stdlib/commit/760a0a1aab281e0a1b043b526eac9592551cffb8) - add `nullaryBlockSize` to namespace
-   [`0ed2dc6`](https://github.com/stdlib-js/stdlib/commit/0ed2dc6083a20d0f90e653191778da2a9ddf9105) - add `@stdlib/ndarray/base/nullary-tiling-block-size`

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`3aec20d`](https://github.com/stdlib-js/stdlib/commit/3aec20d84a70edd88ac294294bb733cabb544d66) - remove leftover disabled lint rule
-   [`a763ac4`](https://github.com/stdlib-js/stdlib/commit/a763ac4c03c49343e3f06ba93325f39a20da97cc) - allow downcast from `float64` to `complex64`
-   [`267e16e`](https://github.com/stdlib-js/stdlib/commit/267e16e021c86a2dbfeefc4112b3008ac7638688) - add support for complex numbers and provided ndarrays having arbitrary rank
-   [`c8417b0`](https://github.com/stdlib-js/stdlib/commit/c8417b07e7637b7c5c2336191d9b3288a0e5a228) - add support for assigning real-valued elements to complex-valued elements
-   [`46d5210`](https://github.com/stdlib-js/stdlib/commit/46d52108725f354f62312121e797195cbbfe7611) - address unterminated macro
-   [`39b2b0d`](https://github.com/stdlib-js/stdlib/commit/39b2b0da7407b46375ee9897ce60452f5179cf1b) - use correct type for dispatch object
-   [`8874562`](https://github.com/stdlib-js/stdlib/commit/8874562a8e3383393bef0e1220080fb20a99880f) - add missing support for minimal ndarray-like objects not supporting a strides property
-   [`b75bcc2`](https://github.com/stdlib-js/stdlib/commit/b75bcc2e8807ea3f2ec8d8803bb6f4106bd11d0f) - add missing argument
-   [`c13a4d5`](https://github.com/stdlib-js/stdlib/commit/c13a4d58f04d875125481add5d68e1e2052b19ce) - add missing argument
-   [`6a6225d`](https://github.com/stdlib-js/stdlib/commit/6a6225d3d7a9a7e97387c1d1b3dff09c702eddd7) - add missing argument
-   [`9741d55`](https://github.com/stdlib-js/stdlib/commit/9741d5527de099260554aa7f4e2e4ca4c3e2cd2a) - add missing argument
-   [`a5ce155`](https://github.com/stdlib-js/stdlib/commit/a5ce155e3f2da8176e848e5fd75833a7a943fdb6) - add missing argument
-   [`c539bd1`](https://github.com/stdlib-js/stdlib/commit/c539bd17b8cd17ca3a37a958626dbd6df2e25477) - add missing argument
-   [`c142624`](https://github.com/stdlib-js/stdlib/commit/c1426240f375b6c864a2d59368694ac09d7637f6) - add missing argument
-   [`61aa8e7`](https://github.com/stdlib-js/stdlib/commit/61aa8e7e7d3d64e9bac8b51d34b1b734a24a84de) - add missing argument
-   [`65d964f`](https://github.com/stdlib-js/stdlib/commit/65d964fc0d0cde545a0e15fd34bcfcdec5eb01b6) - add missing argument
-   [`72c6fa0`](https://github.com/stdlib-js/stdlib/commit/72c6fa09c02e49ff622030040703aee18ddfd3e8) - rename alias from `ndorder` to `ndarrayOrder` to match existing convention
-   [`09306de`](https://github.com/stdlib-js/stdlib/commit/09306deea6b832fdc8b6bf11a853cf2c5eab8108) - ensure consistent results when provided a minimal zero-dimensional ndarray
-   [`bc1768e`](https://github.com/stdlib-js/stdlib/commit/bc1768ea93ed7c72ce90dd4ade9b6786603381b8) - prevent creating writable views when an input array is read-only
-   [`64bd3a8`](https://github.com/stdlib-js/stdlib/commit/64bd3a808f060dc2004d130c2cb974b100527e82) - prevent creating writable views when provided a read-only array
-   [`92b814f`](https://github.com/stdlib-js/stdlib/commit/92b814fe9446bc9f31aed4fb151e6f8bf75213da) - update parameter name to match docs
-   [`69e0a71`](https://github.com/stdlib-js/stdlib/commit/69e0a718dd5b79eae03864b276b635754396d9a0) - update parameter name to match docs
-   [`8fabec9`](https://github.com/stdlib-js/stdlib/commit/8fabec9ee825644e00b6088d1684ca6bef752a8a) - add missing check for an output array which is read-only
-   [`8d7dfdc`](https://github.com/stdlib-js/stdlib/commit/8d7dfdc706aea0628b8d8fce181fae12bcb049c2) - add missing argument
-   [`09b4354`](https://github.com/stdlib-js/stdlib/commit/09b435430b5f5a1809e409d8b64bd3974fc56ccb) - rename parameter to match docs
-   [`2910f80`](https://github.com/stdlib-js/stdlib/commit/2910f803215131c7ba9c9e1eb71875a6305cd402) - address broken benchmarks for out-of-bounds slices
-   [`eae0905`](https://github.com/stdlib-js/stdlib/commit/eae09050d3e8bcf751636d469b997d54db1fac9c) - ensure support for slicing zero-dimensional arrays
-   [`aaaf01e`](https://github.com/stdlib-js/stdlib/commit/aaaf01e43bfef9b8b3c2c9d3f703b3e95e0524b9) - use correct format specifier in error message
-   [`c636c08`](https://github.com/stdlib-js/stdlib/commit/c636c084bae9899fff1e667f00ecf9a71dd61175) - address bug when resolving buffer index of the first element indexed by a slice
-   [`fcbe4c1`](https://github.com/stdlib-js/stdlib/commit/fcbe4c18fd4ebfad0466b56b4c19abda6cdb4c2b) - address indexing expression errors and refactor to use `ndarray/base/slice`
-   [`e17e199`](https://github.com/stdlib-js/stdlib/commit/e17e1999c8d3f29a7b9fe509ce3fb05db05aaf39) - address dimension reduction bug
-   [`fb65dfe`](https://github.com/stdlib-js/stdlib/commit/fb65dfe5b36b35ad8b3747df6ddb693a5b62d171) - use `Collection`, rather than `ArrayLike`
-   [`0deb1be`](https://github.com/stdlib-js/stdlib/commit/0deb1be1f1efe2cc98bd944ab1c50cc885cf523b) - update import path for `Collection` type definition
-   [`32a2827`](https://github.com/stdlib-js/stdlib/commit/32a282799ffd272d2a0554e81755a14923564e51) - update import paths for complex type defs
-   [`b4dbeae`](https://github.com/stdlib-js/stdlib/commit/b4dbeaebb752c2494a156cd6f92d7055bea024ec) - set correct package names
-   [`2ef370c`](https://github.com/stdlib-js/stdlib/commit/2ef370c299de57a389c57f1815824b05665c9ece) - add missing test fixture [(#1054)](https://github.com/stdlib-js/stdlib/pull/1054)
-   [`23b99ac`](https://github.com/stdlib-js/stdlib/commit/23b99acc256b4c9034347ed42ba21f202caedda8) - resolve C lint errors
-   [`fe527ef`](https://github.com/stdlib-js/stdlib/commit/fe527ef22a44592d7eaa0adbded47730248eaa74) - fix require path
-   [`06712ce`](https://github.com/stdlib-js/stdlib/commit/06712ce614899b7bf573e6323532a48a452526fe) - fix package name and keywords
-   [`64a7e92`](https://github.com/stdlib-js/stdlib/commit/64a7e9272da47f0b0a7afd8a5f4d5be613cbfb8d) - add missing variable declaration

</section>

<!-- /.bug-fixes -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`6cd4e38`](https://github.com/stdlib-js/stdlib/commit/6cd4e38150c7b040fa6266f71113b35944896167): rename aliases

    -   To migrate, users should make the following name changes:
        ndoffset => ndarrayOffset
        ndshape => ndarrayShape
        ndstrides => ndarrayStrides
        This renaming allows for more consistent naming conventions with
        other ndarray utility functions.

-   [`7ae5741`](https://github.com/stdlib-js/stdlib/commit/7ae574143c9716c82cea6cbf839a20b70a9cdfe0): update minimum TypeScript version to 4.1

    -   To migrate, users should upgrade their TypeScript version to at least version 4.1.

-   [`015ff99`](https://github.com/stdlib-js/stdlib/commit/015ff99285585b1a9267a8ad3f8c856e64742dfd): increase minimum TypeScript version
-   [`1e78f7b`](https://github.com/stdlib-js/stdlib/commit/1e78f7b05c30245bd7ae22991ee021ae38a90a53): rename `isIntegralDataType` to `isIntegerDataType`

    -   To migrate, users should update their usage accordingly.

-   [`d45a05b`](https://github.com/stdlib-js/stdlib/commit/d45a05b03973bf5b6a5e97cb4bc8c0aba3a68a12): rename `integral` to `integer`

    -   To migrate, users should update their code to use `integer` rather
        than `integral` to refer to the policy/kind which includes both
        signed and unsigned integer dtypes.

-   [`f07f1ce`](https://github.com/stdlib-js/stdlib/commit/f07f1cedbfa64e81f21fcea8bb4e7ccbc67bde35): `dtype` argument replaced by `options` argument

    -   In order to migrate to the new API, users should replace any
        `dtype` argument usage with an equivalent `options` argument.

-   [`171fc57`](https://github.com/stdlib-js/stdlib/commit/171fc571b800ceb803d7d925cd871fc9bbcd7e8c): must provide `order` argument.

    -   To migrate, users should explicitly provide an `order` argument as
        a third argument when invoking `scalar2ndarray`.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`18d7b79`](https://github.com/stdlib-js/stdlib/commit/18d7b79b109b7a144bc343d528b6aec1cbd38bd9) - **docs:** fix comment _(by Athan Reines)_
-   [`f74d56a`](https://github.com/stdlib-js/stdlib/commit/f74d56a193844b0173a5b5b8eae406f927e53b23) - **docs:** fix comment _(by Athan Reines)_
-   [`471e925`](https://github.com/stdlib-js/stdlib/commit/471e9257d5ca06d13a3c9faf7594d96870deeff0) - **docs:** fix comment _(by Athan Reines)_
-   [`52556c3`](https://github.com/stdlib-js/stdlib/commit/52556c32f126881ddcd1aaf8b1b0baf85ac78e59) - **docs:** fix examples _(by Athan Reines)_
-   [`ec6d1ed`](https://github.com/stdlib-js/stdlib/commit/ec6d1edc85b345d8bd0a4034d2bc2b0c6445d155) - **docs:** fix error description _(by Athan Reines)_
-   [`b01d709`](https://github.com/stdlib-js/stdlib/commit/b01d7098eca0cb303d820723d45e8c3e9828a944) - **feat:** add `nditerMatrixEntries` to namespace _(by Athan Reines)_
-   [`5f80a15`](https://github.com/stdlib-js/stdlib/commit/5f80a15dcb950ca672331f0fc276b10bc7c06105) - **feat:** add `ndarray/iter/matrix-entries` _(by Athan Reines)_
-   [`7685072`](https://github.com/stdlib-js/stdlib/commit/7685072aff78337a4ba796cb1ac4a6f5eb9d6a4d) - **feat:** add `nditerColumnEntries` to namespace _(by Athan Reines)_
-   [`aeccc0d`](https://github.com/stdlib-js/stdlib/commit/aeccc0da93a0cd2ad37e8e8bb69494e8453b068e) - **feat:** add `ndarray/iter/column-entries` _(by Athan Reines)_
-   [`ba9ef60`](https://github.com/stdlib-js/stdlib/commit/ba9ef60faebdc0d38428e2d487e71d0324538985) - **docs:** fix grammar typo _(by Athan Reines)_
-   [`5ab2e80`](https://github.com/stdlib-js/stdlib/commit/5ab2e80c8cbc08556636e42eeca94340dcb77ca4) - **docs:** update comments _(by Athan Reines)_
-   [`dc1e33f`](https://github.com/stdlib-js/stdlib/commit/dc1e33f6720ea3f7714f4b76c60a777efd650645) - **docs:** update returns annotation _(by Athan Reines)_
-   [`b96a9a2`](https://github.com/stdlib-js/stdlib/commit/b96a9a24e8028d366f5435b793cd285a3565e008) - **feat:** add `nditerRowEntries` to namespace _(by Athan Reines)_
-   [`344aa9e`](https://github.com/stdlib-js/stdlib/commit/344aa9e386486ee8b5af3edd2bd788db19f338e1) - **feat:** add `ndarray/iter/row-entries` _(by Athan Reines)_
-   [`29d99d7`](https://github.com/stdlib-js/stdlib/commit/29d99d75414e9559ce2938cc19e4bc13af1d4968) - **feat:** add `nditerMatrices` to namespace _(by Athan Reines)_
-   [`88a673c`](https://github.com/stdlib-js/stdlib/commit/88a673c7ed8f97ab14df8f26c60211f634994108) - **feat:** add `ndarray/iter/matrices` _(by Athan Reines)_
-   [`3aec20d`](https://github.com/stdlib-js/stdlib/commit/3aec20d84a70edd88ac294294bb733cabb544d66) - **fix:** remove leftover disabled lint rule _(by Athan Reines)_
-   [`d73bbf4`](https://github.com/stdlib-js/stdlib/commit/d73bbf43d222f935085f8ecf7526e5f57835f74e) - **build:** replace lint directives _(by Philipp Burckhardt)_
-   [`bf2cf8b`](https://github.com/stdlib-js/stdlib/commit/bf2cf8b0424e608a4e3abb6d18a8b44d790aa99c) - **build:** remove tslint directives _(by Philipp Burckhardt)_
-   [`453dd85`](https://github.com/stdlib-js/stdlib/commit/453dd85b5dd186d2b4d458256fe84906e1503fe2) - **build:** remove tslint directives _(by Philipp Burckhardt)_
-   [`7faffe3`](https://github.com/stdlib-js/stdlib/commit/7faffe325bbf186b14c3dfef621e9d4cc56b47ff) - **feat:** update namespace TypeScript declarations [(#1122)](https://github.com/stdlib-js/stdlib/pull/1122) _(by stdlib-bot, Athan Reines)_
-   [`a17f2aa`](https://github.com/stdlib-js/stdlib/commit/a17f2aaed3f2449944d5c5d348e9550087ff7a87) - **docs:** update namespace table of contents [(#1116)](https://github.com/stdlib-js/stdlib/pull/1116) _(by stdlib-bot, Athan Reines)_
-   [`c54dc22`](https://github.com/stdlib-js/stdlib/commit/c54dc2221daaeb94f148dd042f68f28e27afee34) - **feat:** add `ndsliceDimensionFrom` _(by Athan Reines)_
-   [`aeab98d`](https://github.com/stdlib-js/stdlib/commit/aeab98dc6f81a6266e0c2d61645f2b85850d263f) - **feat:** add `ndarray/slice-dimension-from` _(by Athan Reines)_
-   [`ce8a312`](https://github.com/stdlib-js/stdlib/commit/ce8a3129e8f00c590cc4c7350d25dacef0873ea8) - **test:** update test description _(by Athan Reines)_
-   [`0dd9ce5`](https://github.com/stdlib-js/stdlib/commit/0dd9ce57938da76ad290687c521e123d7c3bf306) - **test:** update test cases _(by Athan Reines)_
-   [`3fc3d44`](https://github.com/stdlib-js/stdlib/commit/3fc3d44bb885d6d8b31a2a31b614941d074c01d8) - **docs:** fix example _(by Athan Reines)_
-   [`1b0fc06`](https://github.com/stdlib-js/stdlib/commit/1b0fc06ec87f77a925ec0881f3aeda270759be14) - **feat:** add `ndsliceDimensionTo` to namespace _(by Athan Reines)_
-   [`f9774e0`](https://github.com/stdlib-js/stdlib/commit/f9774e088c9d5e471a3bd8379b913561a8d7c64c) - **feat:** add `ndarray/slice-dimension-to` _(by Athan Reines)_
-   [`7193f92`](https://github.com/stdlib-js/stdlib/commit/7193f92f82b1335c5527c6a8b3d1f36f866cff2e) - **test:** update test description to use consistent language _(by Athan Reines)_
-   [`d90228a`](https://github.com/stdlib-js/stdlib/commit/d90228a01f71e0b0a9e443377e711549040ecf31) - **feat:** add `sliceDimensionFrom` to namespace _(by Athan Reines)_
-   [`de5ef5e`](https://github.com/stdlib-js/stdlib/commit/de5ef5e1b15d235a28570f92fb5c12b1958227b5) - **feat:** add `ndarray/base/slice-dimension-from` _(by Athan Reines)_
-   [`229ab6e`](https://github.com/stdlib-js/stdlib/commit/229ab6efd7b1b93991b78a9399d071e23522e633) - **feat:** add `sliceDimensionTo` to namespace _(by Athan Reines)_
-   [`cb19b0e`](https://github.com/stdlib-js/stdlib/commit/cb19b0ed2878a48c3fe70cef41695ac587fa1907) - **docs:** update parameter description _(by Athan Reines)_
-   [`177eb1f`](https://github.com/stdlib-js/stdlib/commit/177eb1f9403d09272254662c38eb92ecf2bb2398) - **docs:** update parameter description _(by Athan Reines)_
-   [`3eb7c44`](https://github.com/stdlib-js/stdlib/commit/3eb7c445c25a352075cd32b826ec399fdb8f2775) - **feat:** add `ndarray/base/slice-dimension-to` _(by Athan Reines)_
-   [`4ee7e66`](https://github.com/stdlib-js/stdlib/commit/4ee7e66b7800ec8f720d5120a746c0f7a01662c9) - **docs:** fix typo _(by Athan Reines)_
-   [`21396dd`](https://github.com/stdlib-js/stdlib/commit/21396dd772ca631e3c6899999e40ab72925bc771) - **docs:** fix typo _(by Athan Reines)_
-   [`244aa35`](https://github.com/stdlib-js/stdlib/commit/244aa355c7767363ecc7745ca02744067c619f5f) - **docs:** remove unused requires _(by Athan Reines)_
-   [`0ac2169`](https://github.com/stdlib-js/stdlib/commit/0ac21696a8b6a4c9fca124edb92beaa923de2143) - **docs:** remove unused requires _(by Athan Reines)_
-   [`3aeb245`](https://github.com/stdlib-js/stdlib/commit/3aeb2455e4c6293f9c979355e2ea0755a250501b) - **docs:** remove unused requires _(by Athan Reines)_
-   [`af588fe`](https://github.com/stdlib-js/stdlib/commit/af588fed3d9d59a4e775ab691ee5d01d5d52fa1d) - **docs:** remove unused requires _(by Athan Reines)_
-   [`9061852`](https://github.com/stdlib-js/stdlib/commit/9061852038a6d4dc558baddfed0ff5d05ab2e6ae) - **docs:** remove unused requires _(by Athan Reines)_
-   [`fceed60`](https://github.com/stdlib-js/stdlib/commit/fceed6025372853e2bac1274dbfa83f69ebbf38e) - **docs:** remove unused requires _(by Athan Reines)_
-   [`f8f5ed5`](https://github.com/stdlib-js/stdlib/commit/f8f5ed57bcb3be1ff656d1d00a559cbbafca3e83) - **docs:** remove used requires _(by Athan Reines)_
-   [`2c57a3d`](https://github.com/stdlib-js/stdlib/commit/2c57a3d5e100df23e0d638ca44937c4026b0af08) - **docs:** remove unused requires _(by Athan Reines)_
-   [`d717347`](https://github.com/stdlib-js/stdlib/commit/d717347f290f6c738c47131a1557da42228ccd39) - **refactor:** use utility to normalize an index _(by Athan Reines)_
-   [`67592b8`](https://github.com/stdlib-js/stdlib/commit/67592b82b088e4b8516f4f5e210368c96cbb4c11) - **feat:** add `normalizeIndex` to namespace _(by Athan Reines)_
-   [`d57a9aa`](https://github.com/stdlib-js/stdlib/commit/d57a9aa0e900bde98c302a7ee711aed8be127056) - **docs:** update heading _(by Athan Reines)_
-   [`4b3b43d`](https://github.com/stdlib-js/stdlib/commit/4b3b43d45f39775896743ec9d5d2df8c0baa4d79) - **docs:** update heading _(by Athan Reines)_
-   [`512c8a8`](https://github.com/stdlib-js/stdlib/commit/512c8a8f75a158a42f9ea9113bda929e0c28519e) - **feat:** add `ndarray/base/normalize-index` _(by Athan Reines)_
-   [`a41ecbd`](https://github.com/stdlib-js/stdlib/commit/a41ecbd20541d1f60bc30db109b2599021cc4e47) - **feat:** add `sliceFrom` to namespace _(by Athan Reines)_
-   [`7f80a7c`](https://github.com/stdlib-js/stdlib/commit/7f80a7cdf828e50f98b963df45b2c9262c501a14) - **feat:** add `ndarray/base/slice-from` _(by Athan Reines)_
-   [`6a52a46`](https://github.com/stdlib-js/stdlib/commit/6a52a46aa5478a0ee2fc6b946a8665788dbbaec7) - **refactor:** use assertion utility _(by Athan Reines)_
-   [`54401ac`](https://github.com/stdlib-js/stdlib/commit/54401acffc828b45fbe3cabe6b17f305cb4170b0) - **feat:** add `sliceTo` to namespace _(by Athan Reines)_
-   [`4da3db2`](https://github.com/stdlib-js/stdlib/commit/4da3db265d7a7ab8dd6e91eb55d3ab393a2789f3) - **feat:** add `ndarray/base/slice-to` _(by Athan Reines)_
-   [`2934e57`](https://github.com/stdlib-js/stdlib/commit/2934e576d314c60fc6198228d33282a1ab4f76c1) - **feat:** add `flipud` to namespace _(by Athan Reines)_
-   [`316273f`](https://github.com/stdlib-js/stdlib/commit/316273feed1a28304e7e4a1612831e257fc6e9e2) - **feat:** add `ndarray/base/flipud` _(by Athan Reines)_
-   [`013beaa`](https://github.com/stdlib-js/stdlib/commit/013beaa9f51f64fb56a25ab95dc85a0f849dc1ad) - **feat:** add `fliplr` to namespace _(by Athan Reines)_
-   [`bb9e0a4`](https://github.com/stdlib-js/stdlib/commit/bb9e0a4dc183c68ffd21fecc1130cb4bac303597) - **feat:** add `ndarray/base/fliplr` _(by Athan Reines)_
-   [`b390e0b`](https://github.com/stdlib-js/stdlib/commit/b390e0bdfc5f184568b70ddd3d9b4a9cd92dbf9e) - **feat:** add `reverseDimension` to namespace _(by Athan Reines)_
-   [`86f5a89`](https://github.com/stdlib-js/stdlib/commit/86f5a894a141d677a19ee54e1263dacb165a177c) - **feat:** add `ndarray/base/reverse-dimension` _(by Athan Reines)_
-   [`c6128d2`](https://github.com/stdlib-js/stdlib/commit/c6128d2bd4505180493013dfefaa2b3292d4404a) - **test:** add test cases for negative dimension indices _(by Athan Reines)_
-   [`b93826a`](https://github.com/stdlib-js/stdlib/commit/b93826a118ec82feecf5da6cdb66fd6cf5d86e6c) - **test:** add test cases for negative dimension indices _(by Athan Reines)_
-   [`d1efd51`](https://github.com/stdlib-js/stdlib/commit/d1efd5153de57df1926a497ac56bb66c0f23329a) - **refactor:** use base array utility to create argument array _(by Athan Reines)_
-   [`be83095`](https://github.com/stdlib-js/stdlib/commit/be83095aaf7d0dec724ac1d42135459f33ca38af) - **feat:** add `reverse` to namespace _(by Athan Reines)_
-   [`aff949b`](https://github.com/stdlib-js/stdlib/commit/aff949b5c2ee01b9aef69e471c735691b27ec370) - **feat:** add `ndarray/base/reverse` _(by Athan Reines)_
-   [`89ff3eb`](https://github.com/stdlib-js/stdlib/commit/89ff3eb40b71405e4df16f2f876621ac0e114259) - **refactor:** use utility to create a MultiSlice from a list of arguments _(by Athan Reines)_
-   [`17d37fd`](https://github.com/stdlib-js/stdlib/commit/17d37fda2dfd259ca643841a3dfe3b5f4f80587e) - **refactor:** use utility to create a MultiSlice from a list of arguments _(by Athan Reines)_
-   [`654cb7e`](https://github.com/stdlib-js/stdlib/commit/654cb7e3f563edb835a1705b4d99c31fcd57d1fa) - **refactor:** use utility to create a MultiSlice from a list of arguments _(by Athan Reines)_
-   [`fe69034`](https://github.com/stdlib-js/stdlib/commit/fe6903497b6f745d27a2cfca5ea290de06e4a5a1) - **refactor:** use utility to create a MultiSlice from a list of arguments _(by Athan Reines)_
-   [`0fa588f`](https://github.com/stdlib-js/stdlib/commit/0fa588fa4f4eb1b45f405838d2252a8b9a4aab88) - **refactor:** use utility to create a MultiSlice from a list of arguments _(by Athan Reines)_
-   [`aabbb4e`](https://github.com/stdlib-js/stdlib/commit/aabbb4eaff80556d2320d75cf9520f5b01352e50) - **feat:** add loop functions for downcasting floating-point dtypes _(by Athan Reines)_
-   [`b621204`](https://github.com/stdlib-js/stdlib/commit/b621204db5caea8e9474ca11a17390426a6481c3) - **refactor:** use assertion utility for mostly safe casts _(by Athan Reines)_
-   [`733ee49`](https://github.com/stdlib-js/stdlib/commit/733ee4954b08c24007460390d688fe86bb1e8fae) - **feat:** add support for a `mostly-safe` casting mode _(by Athan Reines)_
-   [`1aefe83`](https://github.com/stdlib-js/stdlib/commit/1aefe83e90f109989a001e85ca25ed278a7c3a50) - **feat:** add `isMostlySafeDataTypeCast` to namespace _(by Athan Reines)_
-   [`a8290c4`](https://github.com/stdlib-js/stdlib/commit/a8290c4059e1aa16ed2388a02c5637e58659ae01) - **feat:** add `ndarray/base/assert/is-mostly-safe-data-type-cast` _(by Athan Reines)_
-   [`a763ac4`](https://github.com/stdlib-js/stdlib/commit/a763ac4c03c49343e3f06ba93325f39a20da97cc) - **fix:** allow downcast from `float64` to `complex64` _(by Athan Reines)_
-   [`32d8d05`](https://github.com/stdlib-js/stdlib/commit/32d8d0583c9810eb6eb740a54a84921f7a712a3e) - **docs:** document support for `mostly-safe` casting mode _(by Athan Reines)_
-   [`fc82b83`](https://github.com/stdlib-js/stdlib/commit/fc82b835423892d4e354ae3aec2ec3823565f3d4) - **docs:** document `mostly-safe` casting mode _(by Athan Reines)_
-   [`12ee2c9`](https://github.com/stdlib-js/stdlib/commit/12ee2c9e8cd35134cc91dd32dd609144e76b8686) - **feat:** add `mostly-safe` casting mode _(by Athan Reines)_
-   [`1ee8ca1`](https://github.com/stdlib-js/stdlib/commit/1ee8ca150bc67b905084fe89d20f6102ed823794) - **feat:** add `ndarrayMostlySafeCasts` to namespace _(by Athan Reines)_
-   [`eff3cdd`](https://github.com/stdlib-js/stdlib/commit/eff3cdd2245ee7c9265d38f2d31b49bc7f4400d8) - **feat:** add `ndarray/mostly-safe-casts` _(by Athan Reines)_
-   [`267e16e`](https://github.com/stdlib-js/stdlib/commit/267e16e021c86a2dbfeefc4112b3008ac7638688) - **fix:** add support for complex numbers and provided ndarrays having arbitrary rank _(by Athan Reines)_
-   [`e5e8db8`](https://github.com/stdlib-js/stdlib/commit/e5e8db8c741f5195fe0b9d823a6eff6d1011b6a6) - **chore:** add TODO _(by Athan Reines)_
-   [`5ec7c84`](https://github.com/stdlib-js/stdlib/commit/5ec7c84218508cd2c188764951042c838167bc8f) - **chore:** add TODO _(by Athan Reines)_
-   [`a174903`](https://github.com/stdlib-js/stdlib/commit/a174903fecf53776cf2a283c932f1602145326ce) - **chore:** add TODO _(by Athan Reines)_
-   [`f4cb44c`](https://github.com/stdlib-js/stdlib/commit/f4cb44c4a2f34211b7f53aa1e7e49e564445268b) - **feat:** add `assign` to namespace _(by Athan Reines)_
-   [`4711195`](https://github.com/stdlib-js/stdlib/commit/471119503f0230ea0078a40a93d9f790cfec3e02) - **style:** disable lint rule _(by Athan Reines)_
-   [`5a97436`](https://github.com/stdlib-js/stdlib/commit/5a97436e934c0759dce08a5b9ba46717b370fd31) - **refactor:** use `ndarray/base/assign` for assignment _(by Athan Reines)_
-   [`c8417b0`](https://github.com/stdlib-js/stdlib/commit/c8417b07e7637b7c5c2336191d9b3288a0e5a228) - **fix:** add support for assigning real-valued elements to complex-valued elements _(by Athan Reines)_
-   [`46d5210`](https://github.com/stdlib-js/stdlib/commit/46d52108725f354f62312121e797195cbbfe7611) - **fix:** address unterminated macro _(by Athan Reines)_
-   [`39b2b0d`](https://github.com/stdlib-js/stdlib/commit/39b2b0da7407b46375ee9897ce60452f5179cf1b) - **fix:** use correct type for dispatch object _(by Athan Reines)_
-   [`ec59584`](https://github.com/stdlib-js/stdlib/commit/ec59584921dfb496f926c6a72f0278f667b01a02) - **docs:** fix providing of extraneous argument _(by Athan Reines)_
-   [`c28a16e`](https://github.com/stdlib-js/stdlib/commit/c28a16e50e84bc0fb8dd16b644f83b60248fe3b7) - **feat:** add `ndarray/base/assign` _(by Athan Reines)_
-   [`248d4e0`](https://github.com/stdlib-js/stdlib/commit/248d4e092bb84bb80266ebce30cb3224695cc39c) - **docs:** fix error description _(by Athan Reines)_
-   [`d334294`](https://github.com/stdlib-js/stdlib/commit/d334294dec1b4921b6d0d6a5b42234ab09e2ca11) - **chore:** add keyword _(by Athan Reines)_
-   [`b8f8c28`](https://github.com/stdlib-js/stdlib/commit/b8f8c28db9816e6fb5b0cee0ad61f377f6815d65) - **chore:** add keyword _(by Athan Reines)_
-   [`5660dc8`](https://github.com/stdlib-js/stdlib/commit/5660dc86e4a4738c5a9b8f4357639d2d98460a8d) - **chore:** add keyword _(by Athan Reines)_
-   [`a2ee99a`](https://github.com/stdlib-js/stdlib/commit/a2ee99a77edf1e2aed7e79624e5159aa7652b94f) - **chore:** add keyword _(by Athan Reines)_
-   [`c9b2252`](https://github.com/stdlib-js/stdlib/commit/c9b22527ae39831cd16f6f250b27821badc4bddf) - **chore:** add keyword _(by Athan Reines)_
-   [`c741ca0`](https://github.com/stdlib-js/stdlib/commit/c741ca0797dc58e9d912db708c832f0e1ed8b7e3) - **chore:** add keyword _(by Athan Reines)_
-   [`67e62cb`](https://github.com/stdlib-js/stdlib/commit/67e62cb41fa15c58d9c29532db4eac8ab3dcd0ba) - **chore:** add NumPy alias as a keyword _(by Athan Reines)_
-   [`b5c4543`](https://github.com/stdlib-js/stdlib/commit/b5c454313c1f2cce40a913f889093410608246bf) - **feat:** add `ndsliceDimension` to namespace _(by Athan Reines)_
-   [`2fd5a3a`](https://github.com/stdlib-js/stdlib/commit/2fd5a3a25229f47a859fd86f5f4a8311153c2618) - **feat:** add `ndarray/slice-dimension` _(by Athan Reines)_
-   [`ae27776`](https://github.com/stdlib-js/stdlib/commit/ae27776d5d4827f695a9ad316234d207bf1038d9) - **test:** fix declaration tests _(by Athan Reines)_
-   [`532089a`](https://github.com/stdlib-js/stdlib/commit/532089aa75aaa057c8902ccfe56c245e731bfb30) - **docs:** fix return annotation _(by Athan Reines)_
-   [`9df2f0a`](https://github.com/stdlib-js/stdlib/commit/9df2f0ab1385d4ce8763e5770aa5a099ac324ef1) - **docs:** fix heading _(by Athan Reines)_
-   [`ac561c6`](https://github.com/stdlib-js/stdlib/commit/ac561c6ae65906e40ee96a664f3ed5f920d94285) - **test:** add input argument validation tests _(by Athan Reines)_
-   [`b2569d3`](https://github.com/stdlib-js/stdlib/commit/b2569d342a0e9fee8214cb18de258e61ab0efdd4) - **test:** add missing tests for error conditions _(by Athan Reines)_
-   [`d5e5b40`](https://github.com/stdlib-js/stdlib/commit/d5e5b40c2af6d821edafb3e4827c7e61b6e704e9) - **test:** add test case to ensure full test coverage _(by Athan Reines)_
-   [`c794d6b`](https://github.com/stdlib-js/stdlib/commit/c794d6b070e23aa1ab14d7f7e9a5bf9d8b43b837) - **test:** add test case to ensure full test coverage _(by Athan Reines)_
-   [`da64af1`](https://github.com/stdlib-js/stdlib/commit/da64af1beadcbaa73717ac68566feffb5b5ecc43) - **refactor:** remove obsolete branch _(by Athan Reines)_
-   [`f59a264`](https://github.com/stdlib-js/stdlib/commit/f59a26499caa43e748d6cf1aec868508585f4262) - **refactor:** remove obsolete branch _(by Athan Reines)_
-   [`1d23784`](https://github.com/stdlib-js/stdlib/commit/1d2378420b1e26a0815e458009271e7894809a06) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`199d59c`](https://github.com/stdlib-js/stdlib/commit/199d59c07623b9f003fe6bef18da11a84c30274c) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`3b849ec`](https://github.com/stdlib-js/stdlib/commit/3b849ec1545f4dae310a8350da56a4f42ec04881) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`1bd53fc`](https://github.com/stdlib-js/stdlib/commit/1bd53fcc9394287b8c8dd82abd4ba83266b5aa7f) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`6e15664`](https://github.com/stdlib-js/stdlib/commit/6e15664c61abd383b4511990ba96869c59b96e99) - **refactor:** use accessor utility and rename parameter _(by Athan Reines)_
-   [`86ef740`](https://github.com/stdlib-js/stdlib/commit/86ef74012a1bd35dd6de6046f87f84f8bf219352) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`61db175`](https://github.com/stdlib-js/stdlib/commit/61db175f0cfabf39d2fd3053436a64de3627f5ad) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`71d561c`](https://github.com/stdlib-js/stdlib/commit/71d561cc2b942a92983a38c8bde009d35255c5d1) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`db91a38`](https://github.com/stdlib-js/stdlib/commit/db91a388c5f19d23ca5e09ba090e1b86cf307fb4) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`54bec59`](https://github.com/stdlib-js/stdlib/commit/54bec5942986105b25f88fe9a633df91c837623a) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`279034e`](https://github.com/stdlib-js/stdlib/commit/279034eddb4b9ec511c6001f2c120b9c34bf3cfd) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`836aaf4`](https://github.com/stdlib-js/stdlib/commit/836aaf48a1824e3002122cc67aae3d01a17451a5) - **test:** add test case for zero-dimensional ndarray-like object _(by Athan Reines)_
-   [`8874562`](https://github.com/stdlib-js/stdlib/commit/8874562a8e3383393bef0e1220080fb20a99880f) - **fix:** add missing support for minimal ndarray-like objects not supporting a strides property _(by Athan Reines)_
-   [`693a93d`](https://github.com/stdlib-js/stdlib/commit/693a93d5511cba4f5ad0255bba8415e603e65816) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`b545940`](https://github.com/stdlib-js/stdlib/commit/b5459409877703be84df2e88e2dd2a9617eb05e3) - **refactor:** use top-level accessor packages _(by Athan Reines)_
-   [`0c2ab4c`](https://github.com/stdlib-js/stdlib/commit/0c2ab4cb17253856ebe8fdc07a69032e04851693) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`b75bcc2`](https://github.com/stdlib-js/stdlib/commit/b75bcc2e8807ea3f2ec8d8803bb6f4106bd11d0f) - **fix:** add missing argument _(by Athan Reines)_
-   [`c13a4d5`](https://github.com/stdlib-js/stdlib/commit/c13a4d58f04d875125481add5d68e1e2052b19ce) - **fix:** add missing argument _(by Athan Reines)_
-   [`6a6225d`](https://github.com/stdlib-js/stdlib/commit/6a6225d3d7a9a7e97387c1d1b3dff09c702eddd7) - **fix:** add missing argument _(by Athan Reines)_
-   [`9741d55`](https://github.com/stdlib-js/stdlib/commit/9741d5527de099260554aa7f4e2e4ca4c3e2cd2a) - **fix:** add missing argument _(by Athan Reines)_
-   [`a5ce155`](https://github.com/stdlib-js/stdlib/commit/a5ce155e3f2da8176e848e5fd75833a7a943fdb6) - **fix:** add missing argument _(by Athan Reines)_
-   [`c539bd1`](https://github.com/stdlib-js/stdlib/commit/c539bd17b8cd17ca3a37a958626dbd6df2e25477) - **fix:** add missing argument _(by Athan Reines)_
-   [`c142624`](https://github.com/stdlib-js/stdlib/commit/c1426240f375b6c864a2d59368694ac09d7637f6) - **fix:** add missing argument _(by Athan Reines)_
-   [`61aa8e7`](https://github.com/stdlib-js/stdlib/commit/61aa8e7e7d3d64e9bac8b51d34b1b734a24a84de) - **fix:** add missing argument _(by Athan Reines)_
-   [`65d964f`](https://github.com/stdlib-js/stdlib/commit/65d964fc0d0cde545a0e15fd34bcfcdec5eb01b6) - **fix:** add missing argument _(by Athan Reines)_
-   [`11d1d5d`](https://github.com/stdlib-js/stdlib/commit/11d1d5d61ac0b89f10982bfd44566d4f7fd03408) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`d3d1190`](https://github.com/stdlib-js/stdlib/commit/d3d119010e4cb5a21fc8f07e8ea5508e7bea2111) - **refactor:** use accessor utilities and add TODO _(by Athan Reines)_
-   [`da14441`](https://github.com/stdlib-js/stdlib/commit/da1444138eccd12ecee59c0872ff99655899374f) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`59fe5b7`](https://github.com/stdlib-js/stdlib/commit/59fe5b79e6328439e4e6eccc7563cd1ef2dc8ad9) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`6b7aed1`](https://github.com/stdlib-js/stdlib/commit/6b7aed1cb8f67d76b9a1676fd48d7964f168d3b3) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`725cf2d`](https://github.com/stdlib-js/stdlib/commit/725cf2d5e22b6d745c5c0565dee497b06594d730) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`f0abdf8`](https://github.com/stdlib-js/stdlib/commit/f0abdf87ef922a985a0b5a727dd1a25e06cac934) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`5325a1c`](https://github.com/stdlib-js/stdlib/commit/5325a1c582f04488de7cfb0cf5f4c08a9bef014d) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`ab25d92`](https://github.com/stdlib-js/stdlib/commit/ab25d926bec34f375717276ed31e62c34f97c293) - **refactor:** use accessor utility _(by Athan Reines)_
-   [`b1146ea`](https://github.com/stdlib-js/stdlib/commit/b1146ea457769d51a1c83a95c397f49631716923) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`9e143f8`](https://github.com/stdlib-js/stdlib/commit/9e143f811371fc79236fb9d0b3e97234637749ad) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`43bd26c`](https://github.com/stdlib-js/stdlib/commit/43bd26c238ffadf082186cfb08799b130375e06f) - **refactor:** use accessor utilities _(by Athan Reines)_
-   [`b985417`](https://github.com/stdlib-js/stdlib/commit/b9854176622b79eb7338247ac9d77ec0d22dc3a7) - **feat:** add `data` to namespace _(by Athan Reines)_
-   [`0786d6c`](https://github.com/stdlib-js/stdlib/commit/0786d6c0bc1087b5748b42632c6b8efebcb147ad) - **feat:** add `ndarray/base/data-buffer` _(by Athan Reines)_
-   [`3eeff0a`](https://github.com/stdlib-js/stdlib/commit/3eeff0a0843cbe3c94c814def9f26b5caa4ed429) - **feat:** add `ndarrayDataBuffer` to namespace _(by Athan Reines)_
-   [`a2b2082`](https://github.com/stdlib-js/stdlib/commit/a2b208201a324c5efea72831cc35da60fe560583) - **feat:** add `ndarray/data-buffer` _(by Athan Reines)_
-   [`e9a2610`](https://github.com/stdlib-js/stdlib/commit/e9a26107c8f00762aecd5305d8d98e9ee4a53bd7) - **docs:** add links _(by Athan Reines)_
-   [`3a2e182`](https://github.com/stdlib-js/stdlib/commit/3a2e182a27fd4d6ca7d5b518cf24570c273a2556) - **feat:** add `order` to namespace _(by Athan Reines)_
-   [`64a866a`](https://github.com/stdlib-js/stdlib/commit/64a866a312aae36b2faab5776f73e9c4af9baec6) - **docs:** fix missing hyphen in comment _(by Athan Reines)_
-   [`857a8c7`](https://github.com/stdlib-js/stdlib/commit/857a8c79fd6099e8a34cec07d9b6c89a8e29e77f) - **feat:** add `ndarray/base/order` _(by Athan Reines)_
-   [`6cd4e38`](https://github.com/stdlib-js/stdlib/commit/6cd4e38150c7b040fa6266f71113b35944896167) - **feat:** rename aliases _(by Athan Reines)_
-   [`72c6fa0`](https://github.com/stdlib-js/stdlib/commit/72c6fa09c02e49ff622030040703aee18ddfd3e8) - **fix:** rename alias from `ndorder` to `ndarrayOrder` to match existing convention _(by Athan Reines)_
-   [`b38f7f8`](https://github.com/stdlib-js/stdlib/commit/b38f7f89759f2f8577c1184a9b0cd71d412db8a2) - **feat:** add `ndorder` to namespace _(by Athan Reines)_
-   [`819f02e`](https://github.com/stdlib-js/stdlib/commit/819f02e21e7481d3a43265cb61e9aa1a0d2fd406) - **feat:** add `ndarray/order` _(by Athan Reines)_
-   [`88e5849`](https://github.com/stdlib-js/stdlib/commit/88e58498365a51ba56218c74a4767e89eb5061cc) - **feat:** add `dtype` to namespace _(by Athan Reines)_
-   [`9d9b5ca`](https://github.com/stdlib-js/stdlib/commit/9d9b5ca04c251db89351dabfd1d3868fdee22fd2) - **feat:** add `ndarray/base/dtype` _(by Athan Reines)_
-   [`a0baf19`](https://github.com/stdlib-js/stdlib/commit/a0baf191ee0dd9c4fa49229ced25c00cd25ca4a9) - **feat:** add `ndarrayDataType` to namespace _(by Athan Reines)_
-   [`29df3cf`](https://github.com/stdlib-js/stdlib/commit/29df3cf36888a96512dfade51adf0e3dde320166) - **feat:** add `ndarray/dtype` _(by Athan Reines)_
-   [`13a81fe`](https://github.com/stdlib-js/stdlib/commit/13a81fee0748b91d9d3b5d763054020c72676b6d) - **docs:** fix description _(by Athan Reines)_
-   [`75f46d2`](https://github.com/stdlib-js/stdlib/commit/75f46d2e505f4422f8016331aaf54aa77cd20e33) - **docs:** fix description _(by Athan Reines)_
-   [`ed14448`](https://github.com/stdlib-js/stdlib/commit/ed1444886a2b28f68d09d313c7fe550be337d2b4) - **feat:** add `sliceDimension` to namespace _(by Athan Reines)_
-   [`5ca2f0e`](https://github.com/stdlib-js/stdlib/commit/5ca2f0e339d3580058c55d401045f8e66caaf543) - **feat:** add `ndarray/base/slice-dimension` _(by Athan Reines)_
-   [`a8c0a5e`](https://github.com/stdlib-js/stdlib/commit/a8c0a5e69523eab335a311ca8f86dc4eeeb01eb3) - **docs:** remove throws annotation _(by Athan Reines)_
-   [`6cae75a`](https://github.com/stdlib-js/stdlib/commit/6cae75ae7be925b6bcca3fb503d7371b2ca22894) - **docs:** fix variable names _(by Athan Reines)_
-   [`09306de`](https://github.com/stdlib-js/stdlib/commit/09306deea6b832fdc8b6bf11a853cf2c5eab8108) - **fix:** ensure consistent results when provided a minimal zero-dimensional ndarray _(by Athan Reines)_
-   [`b6571b2`](https://github.com/stdlib-js/stdlib/commit/b6571b2e436559d99e92767a95e95588857205c8) - **feat:** add `strides` to namespace _(by Athan Reines)_
-   [`5a0c235`](https://github.com/stdlib-js/stdlib/commit/5a0c23554e53b29fe6c36148c351699dfefe4ea7) - **feat:** add `ndarray/base/strides` _(by Athan Reines)_
-   [`6eb1720`](https://github.com/stdlib-js/stdlib/commit/6eb1720344be2cc2e1ac46ae1aef501edc0dc4a2) - **feat:** add `ndstrides` to namespace _(by Athan Reines)_
-   [`1407845`](https://github.com/stdlib-js/stdlib/commit/1407845fab9107bcab1834c0017c6424e6accccd) - **feat:** add `ndarray/strides` _(by Athan Reines)_
-   [`ed378b7`](https://github.com/stdlib-js/stdlib/commit/ed378b72c05992f0473dc5891dc4664773949148) - **feat:** add `shape` to namespace _(by Athan Reines)_
-   [`7a6cc2b`](https://github.com/stdlib-js/stdlib/commit/7a6cc2b58a83de238126dc3e899d663b5939167b) - **feat:** add `ndarray/base/shape` _(by Athan Reines)_
-   [`482bd69`](https://github.com/stdlib-js/stdlib/commit/482bd6970166f88f832e4d0e241b2fc1d0d780ea) - **feat:** add `ndshape` to namespace _(by Athan Reines)_
-   [`b76d481`](https://github.com/stdlib-js/stdlib/commit/b76d48151d39b4db1ec0440da235b0f9c042c675) - **feat:** add `ndarray/shape` _(by Athan Reines)_
-   [`8d3b925`](https://github.com/stdlib-js/stdlib/commit/8d3b9255ac8b517c4b815505773bcc71b5c358b4) - **bench:** fix buffer size _(by Athan Reines)_
-   [`43cc884`](https://github.com/stdlib-js/stdlib/commit/43cc884dad74ade7d7dee24f4764ab6c613b497d) - **bench:** fix buffer size _(by Athan Reines)_
-   [`0f8bc08`](https://github.com/stdlib-js/stdlib/commit/0f8bc0882a61b2c54219f37e6d2cb80c50985194) - **feat:** add `offset` to namespace _(by Athan Reines)_
-   [`6743af8`](https://github.com/stdlib-js/stdlib/commit/6743af86ded77d28103a9dbbecbc63d8da9b6059) - **docs:** fix description _(by Athan Reines)_
-   [`08dd5cd`](https://github.com/stdlib-js/stdlib/commit/08dd5cdbbfb2370bc88cf0e223a1371473243c09) - **feat:** add `ndarray/base/offset` _(by Athan Reines)_
-   [`e20c23e`](https://github.com/stdlib-js/stdlib/commit/e20c23e36bdb2904b2aa51a47a5cd674bdc377d0) - **feat:** add `ndoffset` to namespace _(by Athan Reines)_
-   [`6e284c2`](https://github.com/stdlib-js/stdlib/commit/6e284c28a7e00043ffa90077ede849ad3bdb9272) - **feat:** add `ndarray/offset` _(by Athan Reines)_
-   [`6b48944`](https://github.com/stdlib-js/stdlib/commit/6b48944663c08f64956469340e8561704d9923f8) - **feat:** add `ndims` to namespace _(by Athan Reines)_
-   [`dd72b0f`](https://github.com/stdlib-js/stdlib/commit/dd72b0f28dc570151a855a31c9c831fe86f91169) - **feat:** add `ndarray/base/ndims` _(by Athan Reines)_
-   [`94b7c2d`](https://github.com/stdlib-js/stdlib/commit/94b7c2da42e0d782ccd380503ec6770a0c671822) - **feat:** add `ndims` to namespace _(by Athan Reines)_
-   [`e3e6b60`](https://github.com/stdlib-js/stdlib/commit/e3e6b60e161766128d601efc49aa73b21c4ebe54) - **feat:** add `ndarray/ndims` _(by Athan Reines)_
-   [`4471b9a`](https://github.com/stdlib-js/stdlib/commit/4471b9a4ab23dc789069d77eb9c9eb6a08b4b557) - **docs:** fix description _(by Athan Reines)_
-   [`c65450d`](https://github.com/stdlib-js/stdlib/commit/c65450df7733439374fe01c011f3e2f92f7fbdbb) - **docs:** fix description _(by Athan Reines)_
-   [`3514d7d`](https://github.com/stdlib-js/stdlib/commit/3514d7d812aaad71eaaf60dd570bf460758319f2) - **feat:** add `numel` to namespace _(by Athan Reines)_
-   [`de3e5f4`](https://github.com/stdlib-js/stdlib/commit/de3e5f407b421efdc6d08f78851281a613ef6b1c) - **docs:** update comment _(by Athan Reines)_
-   [`657947f`](https://github.com/stdlib-js/stdlib/commit/657947fab94fc9e62005afe17406b1d39c5a3bfa) - **feat:** add `ndarray/numel` _(by Athan Reines)_
-   [`ef501a1`](https://github.com/stdlib-js/stdlib/commit/ef501a18da47c65e159a174d814d15d31627a54f) - **docs:** update parameter name _(by Athan Reines)_
-   [`3e3d62e`](https://github.com/stdlib-js/stdlib/commit/3e3d62e3b7dd32fce3cb16ae1457729fdbecdaf7) - **feat:** add `maybeBroadcastArray` to namespace _(by Athan Reines)_
-   [`634cb2a`](https://github.com/stdlib-js/stdlib/commit/634cb2a9ca66d1ec8f9b16b2d003a6856913702e) - **docs:** fix duplicate note and fix benchmark loop _(by Athan Reines)_
-   [`e96df4a`](https://github.com/stdlib-js/stdlib/commit/e96df4adf3598d2453ab869cec535971d4187c20) - **feat:** add `ndarray/maybe-broadcast-array` _(by Athan Reines)_
-   [`bc1768e`](https://github.com/stdlib-js/stdlib/commit/bc1768ea93ed7c72ce90dd4ade9b6786603381b8) - **fix:** prevent creating writable views when an input array is read-only _(by Athan Reines)_
-   [`64bd3a8`](https://github.com/stdlib-js/stdlib/commit/64bd3a808f060dc2004d130c2cb974b100527e82) - **fix:** prevent creating writable views when provided a read-only array _(by Athan Reines)_
-   [`b45eb8f`](https://github.com/stdlib-js/stdlib/commit/b45eb8f83d224bea7e4bc063535ddb7962964872) - **feat:** add `nditerValues` to namespace _(by Athan Reines)_
-   [`3cc2fdb`](https://github.com/stdlib-js/stdlib/commit/3cc2fdb3b4ba4b60fb52139dc3ffbef267ecfeec) - **feat:** add `ndarray/iter/values` _(by Athan Reines)_
-   [`3fb0d08`](https://github.com/stdlib-js/stdlib/commit/3fb0d0867de3e5e4e201ebda76c202f1651f1d27) - **chore:** add keyword _(by Athan Reines)_
-   [`a2eea70`](https://github.com/stdlib-js/stdlib/commit/a2eea700f6ce9618ac939c493412c262b4c8fd67) - **chore:** add keywords _(by Athan Reines)_
-   [`665ce24`](https://github.com/stdlib-js/stdlib/commit/665ce24b77631e05ab7f1788c5777e2fc7e7cca0) - **feat:** add `nditerEntries` to namespace _(by Athan Reines)_
-   [`6cd1bad`](https://github.com/stdlib-js/stdlib/commit/6cd1badeb9fff42ccb03486ccf7d6c0b53d03350) - **feat:** add `ndarray/iter/entries` _(by Athan Reines)_
-   [`905a042`](https://github.com/stdlib-js/stdlib/commit/905a0427dcde188ab854d94cd313ca7e1e3d5200) - **docs:** fix comment _(by Athan Reines)_
-   [`3d40220`](https://github.com/stdlib-js/stdlib/commit/3d402204446c8f6230cdc699d8f1dc444673aa95) - **refactor:** use base utility to resolve the next Cartesian index _(by Athan Reines)_
-   [`a0a3f9f`](https://github.com/stdlib-js/stdlib/commit/a0a3f9fc1a6d9d5aaa48500c2609b3876d2b7d9a) - **refactor:** use base utility to resolve the next Cartesian index _(by Athan Reines)_
-   [`afdef7b`](https://github.com/stdlib-js/stdlib/commit/afdef7b5b4b2666a95a20395fef83e6871a08c19) - **refactor:** only import specific method _(by Athan Reines)_
-   [`a4c5a86`](https://github.com/stdlib-js/stdlib/commit/a4c5a866e87e35336b13bb73b6b1a53d44f759df) - **refactor:** use base package to resolve the next Cartesian index _(by Athan Reines)_
-   [`49e1d21`](https://github.com/stdlib-js/stdlib/commit/49e1d216375e904a5448da4bf414a3261e1f68ba) - **feat:** add `nextCartesianIndex` to namespace _(by Athan Reines)_
-   [`b355ef7`](https://github.com/stdlib-js/stdlib/commit/b355ef7f0a5a8b653773812a0ee91c486d5b3120) - **test:** add `assign` tests _(by Athan Reines)_
-   [`b8de2da`](https://github.com/stdlib-js/stdlib/commit/b8de2dab6ca473794f646945254f97c839fc31af) - **feat:** add `ndarray/base/next-cartesian-index` _(by Athan Reines)_
-   [`5c7312f`](https://github.com/stdlib-js/stdlib/commit/5c7312f1de2a2e5b6c10c4c4e1c76e7cec8d1620) - **feat:** add `nditerIndices` to namespace _(by Athan Reines)_
-   [`613fb18`](https://github.com/stdlib-js/stdlib/commit/613fb18c3890649335378f7b235a5f06e96860eb) - **feat:** add `ndarray/iter/indices` _(by Athan Reines)_
-   [`92b814f`](https://github.com/stdlib-js/stdlib/commit/92b814fe9446bc9f31aed4fb151e6f8bf75213da) - **fix:** update parameter name to match docs _(by Athan Reines)_
-   [`69e0a71`](https://github.com/stdlib-js/stdlib/commit/69e0a718dd5b79eae03864b276b635754396d9a0) - **fix:** update parameter name to match docs _(by Athan Reines)_
-   [`836b37c`](https://github.com/stdlib-js/stdlib/commit/836b37cf688bfa381fcb3cb3a2dd327f0a94ad19) - **bench:** fix branch check _(by Athan Reines)_
-   [`b1c31b3`](https://github.com/stdlib-js/stdlib/commit/b1c31b32ccffd3dbdd7ebb29a8e0728c02784631) - **bench:** fix branch check _(by Athan Reines)_
-   [`9759a2c`](https://github.com/stdlib-js/stdlib/commit/9759a2c124154866e00bcba3c19647e45079ce56) - **feat:** add `broadcastArray` to namespace _(by Athan Reines)_
-   [`6d0da66`](https://github.com/stdlib-js/stdlib/commit/6d0da668d0d69bfe1a7fdceeceae05b52eada5c1) - **feat:** add `ndarray/broadcast-array` _(by Athan Reines)_
-   [`474e7e4`](https://github.com/stdlib-js/stdlib/commit/474e7e4fb2a15bfc8e9e719692b94044d25a7365) - **feat:** add `nditer2arrayEach` to namespace _(by Athan Reines)_
-   [`19af262`](https://github.com/stdlib-js/stdlib/commit/19af262e0319ea748c0300abfb363fb4561571a6) - **feat:** add `ndarray/iter/to-array-each` _(by Athan Reines)_
-   [`f53e8ef`](https://github.com/stdlib-js/stdlib/commit/f53e8ef9359ccc083045bd01b3c8929c4d138900) - **docs:** add links _(by Athan Reines)_
-   [`d8f8bb2`](https://github.com/stdlib-js/stdlib/commit/d8f8bb2738494c148a9f297dfcf2d6d57e787c66) - **docs:** add links _(by Athan Reines)_
-   [`253a22d`](https://github.com/stdlib-js/stdlib/commit/253a22d97052f4e3cfd1ad02f18b557954a6d7d6) - **docs:** fix imports _(by Athan Reines)_
-   [`f7149ad`](https://github.com/stdlib-js/stdlib/commit/f7149adfb43b24909d710e92ece0bc8f6c4ab2e2) - **docs:** fix imports _(by Athan Reines)_
-   [`9c23309`](https://github.com/stdlib-js/stdlib/commit/9c233099b1cb3304b0158a52e103b01b262fb683) - **feat:** add `nditerColumns` to namespace _(by Athan Reines)_
-   [`8aec891`](https://github.com/stdlib-js/stdlib/commit/8aec8914b2435090b1b466bcdd5820b158da94ef) - **feat:** add `ndarray/iter/columns` _(by Athan Reines)_
-   [`c8bfb98`](https://github.com/stdlib-js/stdlib/commit/c8bfb987426f830b64815fe0785be1b41f00720b) - **docs:** update ToC pattern _(by Athan Reines)_
-   [`fdebad4`](https://github.com/stdlib-js/stdlib/commit/fdebad409c163e0358421db3705d37768c8bca32) - **feat:** add `iter` to namespace _(by Athan Reines)_
-   [`43b42fe`](https://github.com/stdlib-js/stdlib/commit/43b42fe596c9b01fb19d3dd710ef71dfdc738510) - **feat:** add `ndarray/iter` namespace _(by Athan Reines)_
-   [`fda2bf6`](https://github.com/stdlib-js/stdlib/commit/fda2bf6c22937a44b2e17949b437d5bbec08708c) - **feat:** add `ndarray/iter/rows` _(by Athan Reines)_
-   [`657a07f`](https://github.com/stdlib-js/stdlib/commit/657a07f32040037dbc2d10d9429e1f8496895f46) - **docs:** update comment _(by Athan Reines)_
-   [`3aa8ff7`](https://github.com/stdlib-js/stdlib/commit/3aa8ff7bab4bc2837509e30f494de310c2e7f676) - **docs:** add notes concerning applicability of `writable` parameter _(by Athan Reines)_
-   [`0e5e49b`](https://github.com/stdlib-js/stdlib/commit/0e5e49bbbf3f9d9e206e19372425c5a1bd3a6a9f) - **refactor:** rename parameter from `mutable` to `writable` _(by Athan Reines)_
-   [`c99d7ea`](https://github.com/stdlib-js/stdlib/commit/c99d7ea8e1e871c6d2d01018d9a5d2fd9bca6b83) - **docs:** add notes concerning handling of read-only output arrays _(by Athan Reines)_
-   [`8fabec9`](https://github.com/stdlib-js/stdlib/commit/8fabec9ee825644e00b6088d1684ca6bef752a8a) - **fix:** add missing check for an output array which is read-only _(by Athan Reines)_
-   [`882f4e1`](https://github.com/stdlib-js/stdlib/commit/882f4e16d33cd7ab3a4dc900374df631aeec6cf8) - **docs:** fix undefined variable in example _(by Athan Reines)_
-   [`6d9677a`](https://github.com/stdlib-js/stdlib/commit/6d9677a1d879fd369ad1145d43b3334659c5d10f) - **feat:** add `ndsliceAssign` to namespace _(by Athan Reines)_
-   [`389bd3f`](https://github.com/stdlib-js/stdlib/commit/389bd3f2007941c6774cfdc95efc082105afc31e) - **docs:** fix heading _(by Athan Reines)_
-   [`d73d723`](https://github.com/stdlib-js/stdlib/commit/d73d72364028ed44ed35409292c3357399750db8) - **feat:** add `ndarray/slice-assign` _(by Athan Reines)_
-   [`fc66ad8`](https://github.com/stdlib-js/stdlib/commit/fc66ad870122e33f24f390ecd682283e2aba076a) - **docs:** fix import identifier _(by Athan Reines)_
-   [`212c1fa`](https://github.com/stdlib-js/stdlib/commit/212c1fa13fd177b87d0ddfa4e70d411e587d5560) - **feat:** add `sliceAssign` to namespace _(by Athan Reines)_
-   [`599e2ca`](https://github.com/stdlib-js/stdlib/commit/599e2ca8b21323e11e9614202a39ad377cc95ceb) - **docs:** rename examples and add slice assignment example _(by Athan Reines)_
-   [`54858d0`](https://github.com/stdlib-js/stdlib/commit/54858d0033107586ec0b0b823019e75548664bd4) - **feat:** add support for slice assignment and refactor index expression handling _(by Athan Reines)_
-   [`e348e20`](https://github.com/stdlib-js/stdlib/commit/e348e203c4da3c570cea0924b4eb0320999adbc7) - **test:** add casting tests _(by Athan Reines)_
-   [`152ee45`](https://github.com/stdlib-js/stdlib/commit/152ee451e095a2cd2fc94a34331e14c83a3d98e5) - **test:** add broadcasting tests _(by Athan Reines)_
-   [`c90e739`](https://github.com/stdlib-js/stdlib/commit/c90e7393fb2abf6d563581c2e47e8fe707b4cc33) - **feat:** add `ndarray/base/slice-assign` _(by Athan Reines)_
-   [`8d7dfdc`](https://github.com/stdlib-js/stdlib/commit/8d7dfdc706aea0628b8d8fce181fae12bcb049c2) - **fix:** add missing argument _(by Athan Reines)_
-   [`48cb9aa`](https://github.com/stdlib-js/stdlib/commit/48cb9aabdfbeb58af82ad69ebf0754e2802797fd) - **feat:** add support for returning a mutable ndarray view _(by Athan Reines)_
-   [`09b4354`](https://github.com/stdlib-js/stdlib/commit/09b435430b5f5a1809e409d8b64bd3974fc56ccb) - **fix:** rename parameter to match docs _(by Athan Reines)_
-   [`1393caf`](https://github.com/stdlib-js/stdlib/commit/1393caf7604f449cb906428b1c9ea07a13ad482b) - **test:** add ndarray tests _(by Athan Reines)_
-   [`d81786b`](https://github.com/stdlib-js/stdlib/commit/d81786be3cf34d964bfe45ba25704228af41c56a) - **docs:** add link _(by Athan Reines)_
-   [`3574c0a`](https://github.com/stdlib-js/stdlib/commit/3574c0afcb1eb663462ecf5d220a4ede191b96bc) - **docs:** add links _(by Athan Reines)_
-   [`e11b048`](https://github.com/stdlib-js/stdlib/commit/e11b04813691e71b939decf1e053f0669ead8058) - **docs:** rename argument to avoid conflict with function name _(by Athan Reines)_
-   [`c3ff11f`](https://github.com/stdlib-js/stdlib/commit/c3ff11f96e30d608107ed1c7034792b40adc4ca0) - **feat:** add `FancyArray` to namespace _(by Athan Reines)_
-   [`c26a733`](https://github.com/stdlib-js/stdlib/commit/c26a7337fcc5c1d1c50d492d6ea362d7bc360810) - **feat:** add `ndslice` to namespace _(by Athan Reines)_
-   [`2910f80`](https://github.com/stdlib-js/stdlib/commit/2910f803215131c7ba9c9e1eb71875a6305cd402) - **fix:** address broken benchmarks for out-of-bounds slices _(by Athan Reines)_
-   [`1603774`](https://github.com/stdlib-js/stdlib/commit/16037740c1f22f0b69b011e44f8ff7f9744de5d2) - **test:** add test for when providing insufficient slice arguments _(by Athan Reines)_
-   [`b754d5a`](https://github.com/stdlib-js/stdlib/commit/b754d5a428b28386d3ab32506b963e945acd2941) - **style:** disable lint rule _(by Athan Reines)_
-   [`228e4d0`](https://github.com/stdlib-js/stdlib/commit/228e4d076c6205156ae8ba21f873747d52b4b869) - **test:** add tests for different invocation conventions _(by Athan Reines)_
-   [`52ac3f5`](https://github.com/stdlib-js/stdlib/commit/52ac3f5b730023b632fee0589b83cef2cd038d5b) - **docs:** add note concerning matching dimensionality _(by Athan Reines)_
-   [`eae0905`](https://github.com/stdlib-js/stdlib/commit/eae09050d3e8bcf751636d469b997d54db1fac9c) - **fix:** ensure support for slicing zero-dimensional arrays _(by Athan Reines)_
-   [`afda5bd`](https://github.com/stdlib-js/stdlib/commit/afda5bdedf10cc899794385201b356cf45e90334) - **feat:** add `ndarray/slice` _(by Athan Reines)_
-   [`70088a4`](https://github.com/stdlib-js/stdlib/commit/70088a43e057dc3227ecd7180491e165ffd31c51) - **style:** remove extra blank line _(by Athan Reines)_
-   [`976d69a`](https://github.com/stdlib-js/stdlib/commit/976d69a7c27bad4d43cfaf8bdd0d2838363a6d91) - **test:** add tests _(by Athan Reines)_
-   [`2321699`](https://github.com/stdlib-js/stdlib/commit/23216991ba4e9a1d853790581f2108b7fd4318d9) - **test:** add tests _(by Athan Reines)_
-   [`05d7722`](https://github.com/stdlib-js/stdlib/commit/05d7722b6b9941eae7571fc7b8b4dd1c16e3d182) - **test:** add tests _(by Athan Reines)_
-   [`aaaf01e`](https://github.com/stdlib-js/stdlib/commit/aaaf01e43bfef9b8b3c2c9d3f703b3e95e0524b9) - **fix:** use correct format specifier in error message _(by Athan Reines)_
-   [`b9b3ae6`](https://github.com/stdlib-js/stdlib/commit/b9b3ae6452615df30231366ce5cdc8ea9cdbdb5d) - **docs:** add example _(by Athan Reines)_
-   [`c636c08`](https://github.com/stdlib-js/stdlib/commit/c636c084bae9899fff1e667f00ecf9a71dd61175) - **fix:** address bug when resolving buffer index of the first element indexed by a slice _(by Athan Reines)_
-   [`987a311`](https://github.com/stdlib-js/stdlib/commit/987a311a1242d4db19d57be1c9e01b6dc5ba813a) - **test:** add tests _(by Athan Reines)_
-   [`fcbe4c1`](https://github.com/stdlib-js/stdlib/commit/fcbe4c18fd4ebfad0466b56b4c19abda6cdb4c2b) - **fix:** address indexing expression errors and refactor to use `ndarray/base/slice` _(by Athan Reines)_
-   [`15373b4`](https://github.com/stdlib-js/stdlib/commit/15373b4bc5df65314a0fffe20184429f7ad29616) - **feat:** add `slice` to namespace _(by Athan Reines)_
-   [`37ddf6d`](https://github.com/stdlib-js/stdlib/commit/37ddf6d4d84a64c83743a3e18863ad5ea8fd0d6f) - **feat:** add `ndarray/base/slice` _(by Athan Reines)_
-   [`f5f669f`](https://github.com/stdlib-js/stdlib/commit/f5f669fe49db4cb57103fb1c5f4ba2532bf9011b) - **refactor:** use base utility to construct MultiSlice from args array _(by Athan Reines)_
-   [`e17e199`](https://github.com/stdlib-js/stdlib/commit/e17e1999c8d3f29a7b9fe509ce3fb05db05aaf39) - **fix:** address dimension reduction bug _(by Athan Reines)_
-   [`cadd340`](https://github.com/stdlib-js/stdlib/commit/cadd340383dab4e71f41789eb629844fd83b05d6) - **refactor:** use base package for resolving non-reduced dimensions _(by Athan Reines)_
-   [`4f2310d`](https://github.com/stdlib-js/stdlib/commit/4f2310de3494fe36f4b74db309593f63e9d24dcc) - **docs:** update namespace table of contents  [(#1102)](https://github.com/stdlib-js/stdlib/pull/1102 ) _(by stdlib-bot)_
-   [`d358245`](https://github.com/stdlib-js/stdlib/commit/d358245c921277b5069a5baa037582adf22d22f7) - **docs:** fix require paths in README _(by Athan Reines)_
-   [`f4024f0`](https://github.com/stdlib-js/stdlib/commit/f4024f0d2c13cb5c74917228231ae9f6a9793a50) - **docs:** fix rule location _(by Athan Reines)_
-   [`6d60c74`](https://github.com/stdlib-js/stdlib/commit/6d60c74f1eb464d2d3875943c75a1c4b04239984) - **docs:** add horizontal rule _(by Athan Reines)_
-   [`5b30bc7`](https://github.com/stdlib-js/stdlib/commit/5b30bc7bfcd4f52f58e127767d4b74b9248e5e17) - **docs:** fix example _(by Athan Reines)_
-   [`d64f3c7`](https://github.com/stdlib-js/stdlib/commit/d64f3c7831c6490eae291c9de253dfc763052fbb) - **feat:** add TypeScript declarations and add REPL help _(by Athan Reines)_
-   [`fb65dfe`](https://github.com/stdlib-js/stdlib/commit/fb65dfe5b36b35ad8b3747df6ddb693a5b62d171) - **fix:** use `Collection`, rather than `ArrayLike` _(by Athan Reines)_
-   [`eb620f1`](https://github.com/stdlib-js/stdlib/commit/eb620f17546a817ffafaec22ff2a3a87994adad9) - **style:** disable lint rule _(by Athan Reines)_
-   [`87c2569`](https://github.com/stdlib-js/stdlib/commit/87c2569eabbb8a173c4f03fcc75cea7a2aebe8cb) - **test:** add constructor and argument validation tests _(by Athan Reines)_
-   [`f1d9cee`](https://github.com/stdlib-js/stdlib/commit/f1d9cee38667941f3483bcce57366e4cfa6e6ac7) - **docs:** fix heading _(by Athan Reines)_
-   [`4433c86`](https://github.com/stdlib-js/stdlib/commit/4433c8677f64ffe451f267484367d3d9f27e32f5) - **feat:** add `ndarray/fancy` _(by Athan Reines)_
-   [`6039604`](https://github.com/stdlib-js/stdlib/commit/60396048a2220ecc9ebd2d29b9fb4e4b69dfe4ab) - **bench:** refactor benchmarks by splitting across multiple files _(by Athan Reines)_
-   [`9b8ad73`](https://github.com/stdlib-js/stdlib/commit/9b8ad73643ef01a8382e65c668b6a39c01be06a1) - **feat:** convert declaration to generic to provide additional type information _(by Athan Reines)_
-   [`7ae5741`](https://github.com/stdlib-js/stdlib/commit/7ae574143c9716c82cea6cbf839a20b70a9cdfe0) - **feat:** update minimum TypeScript version _(by Philipp Burckhardt)_
-   [`0deb1be`](https://github.com/stdlib-js/stdlib/commit/0deb1be1f1efe2cc98bd944ab1c50cc885cf523b) - **fix:** update import path for `Collection` type definition _(by Athan Reines)_
-   [`32a2827`](https://github.com/stdlib-js/stdlib/commit/32a282799ffd272d2a0554e81755a14923564e51) - **fix:** update import paths for complex type defs _(by Athan Reines)_
-   [`b4dbeae`](https://github.com/stdlib-js/stdlib/commit/b4dbeaebb752c2494a156cd6f92d7055bea024ec) - **fix:** set correct package names _(by Philipp Burckhardt)_
-   [`ab5d324`](https://github.com/stdlib-js/stdlib/commit/ab5d324b547870938b21ebdeecc1f7fda132f321) - **chore:** resolve lint errors _(by Philipp Burckhardt)_
-   [`55866ea`](https://github.com/stdlib-js/stdlib/commit/55866ea8ef1282528b839fd9ce9c43c6a80056f8) - **test:** use strictEqual checks _(by Philipp Burckhardt)_
-   [`45a6884`](https://github.com/stdlib-js/stdlib/commit/45a688482b5b21da325ac425ff14899405d47df1) - **refactor:** use `array/base/flatten` to avoid implicit use of `utils/copy` _(by Athan Reines)_
-   [`2ef370c`](https://github.com/stdlib-js/stdlib/commit/2ef370c299de57a389c57f1815824b05665c9ece) - **fix:** add missing test fixture [(#1054)](https://github.com/stdlib-js/stdlib/pull/1054) _(by Dan Rose)_
-   [`015ff99`](https://github.com/stdlib-js/stdlib/commit/015ff99285585b1a9267a8ad3f8c856e64742dfd) - **feat:** increase minimum TypeScript version _(by Athan Reines)_
-   [`23b99ac`](https://github.com/stdlib-js/stdlib/commit/23b99acc256b4c9034347ed42ba21f202caedda8) - **fix:** resolve C lint errors _(by Athan Reines)_
-   [`28e1c84`](https://github.com/stdlib-js/stdlib/commit/28e1c84390d88044883c9ef940a12f38d66ea3ef) - **docs:** resolve C lint errors _(by Athan Reines)_
-   [`a36b160`](https://github.com/stdlib-js/stdlib/commit/a36b160369dcac098c064e78245e4437008885d2) - **docs:** update namespace table of contents [(#995)](https://github.com/stdlib-js/stdlib/pull/995) _(by stdlib-bot, Athan Reines)_
-   [`adc0378`](https://github.com/stdlib-js/stdlib/commit/adc037897e98e120616fcbb0d854ff8b24445b6d) - **docs:** update namespace TypeScript declarations [(#993)](https://github.com/stdlib-js/stdlib/pull/993) _(by stdlib-bot, Athan Reines)_
-   [`98c37fa`](https://github.com/stdlib-js/stdlib/commit/98c37fa381ef03c24703d76a5b0be4f95727243c) - **feat:** add `unaryOutputDataType` to namespace _(by Athan Reines)_
-   [`eec20f6`](https://github.com/stdlib-js/stdlib/commit/eec20f6aba797b451addbf452384c2c4f2ff1add) - **feat:** add `ndarray/base/unary-output-dtype` _(by Athan Reines)_
-   [`2e884c5`](https://github.com/stdlib-js/stdlib/commit/2e884c5c86b0c66990c0aca78f1c0c8eadd18620) - **remove:** remove `ndarray/base/assert/is-integral-data-type` _(by Athan Reines)_
-   [`40af3d0`](https://github.com/stdlib-js/stdlib/commit/40af3d0d70ffdbbf65d863a2d0f6061c9d98f406) - **test:** use `integer` rather than `integral` _(by Athan Reines)_
-   [`1e78f7b`](https://github.com/stdlib-js/stdlib/commit/1e78f7b05c30245bd7ae22991ee021ae38a90a53) - **feat:** rename `isIntegralDataType` to `isIntegerDataType` _(by Athan Reines)_
-   [`d45a05b`](https://github.com/stdlib-js/stdlib/commit/d45a05b03973bf5b6a5e97cb4bc8c0aba3a68a12) - **feat:** rename `integral` to `integer` _(by Athan Reines)_
-   [`d96fdc9`](https://github.com/stdlib-js/stdlib/commit/d96fdc905898b96fffcc8ab210ad4b4d6c700565) - **feat:** add `ndarray/base/assert/is-integer-data-type` _(by Athan Reines)_
-   [`8707511`](https://github.com/stdlib-js/stdlib/commit/87075115748ada8a4b6872c78c7196d9b6a934fd) - **test:** update list of test values _(by Athan Reines)_
-   [`3d64252`](https://github.com/stdlib-js/stdlib/commit/3d64252e8c076e22298c987fc7237fcaae81023d) - **feat:** add `default` policy _(by Athan Reines)_
-   [`86d02e2`](https://github.com/stdlib-js/stdlib/commit/86d02e26cd8dd87d061ec308a03fb21a54065a0e) - **test:** add comments to explain test value distinction _(by Athan Reines)_
-   [`d0eb2cf`](https://github.com/stdlib-js/stdlib/commit/d0eb2cf2a86e9c9002b3b78218297f3aa57a5ff5) - **feat:** add `isRealDataType` to namespace _(by Athan Reines)_
-   [`889da69`](https://github.com/stdlib-js/stdlib/commit/889da694559f4b0da7670277001dc2414e55edd9) - **feat:** add `ndarray/base/assert/is-real-data-type` _(by Athan Reines)_
-   [`f4e6d5e`](https://github.com/stdlib-js/stdlib/commit/f4e6d5e67845c36dfa62db34eb7bc5e7e707c381) - **test:** update list of policies and add link _(by Athan Reines)_
-   [`59c61bc`](https://github.com/stdlib-js/stdlib/commit/59c61bc90a3ad633d0eda9d6d2acc32d532c940a) - **test:** update list of policies and add link _(by Athan Reines)_
-   [`330207b`](https://github.com/stdlib-js/stdlib/commit/330207b291744c37c851c00bbf934d4ef1957c75) - **test:** update list of policies and add link _(by Athan Reines)_
-   [`1ada629`](https://github.com/stdlib-js/stdlib/commit/1ada629c4201c8190c510cbad971fd57c5045db3) - **test:** update list of policies and add link _(by Athan Reines)_
-   [`1127626`](https://github.com/stdlib-js/stdlib/commit/11276264fde9fc31a2143a1f64db050046bb6085) - **feat:** add `real` policy _(by Athan Reines)_
-   [`bd1017d`](https://github.com/stdlib-js/stdlib/commit/bd1017ddb8dd6fe552675221570186440cdbb4f5) - **feat:** add `numeric` and `real` dtype defaults _(by Athan Reines)_
-   [`03effb2`](https://github.com/stdlib-js/stdlib/commit/03effb27ed971c369883a650dd3f8d079a2acab1) - **feat:** add `real` data type kind _(by Athan Reines)_
-   [`223c329`](https://github.com/stdlib-js/stdlib/commit/223c329d01984ab016fe228c95353709cc6961b2) - **refactor:** use ndarray defaults _(by Athan Reines)_
-   [`9250c59`](https://github.com/stdlib-js/stdlib/commit/9250c59f0791be3281a437b777ca4dcf2ddbc96c) - **refactor:** use ndarray defaults _(by Athan Reines)_
-   [`9dbf98e`](https://github.com/stdlib-js/stdlib/commit/9dbf98ecffc9e72508b2db6d5f4af574a48033be) - **refactor:** use ndarray defaults _(by Athan Reines)_
-   [`d04286d`](https://github.com/stdlib-js/stdlib/commit/d04286dbb94df5a5daf62e008006285b7e84efa5) - **refactor:** use ndarray defaults _(by Athan Reines)_
-   [`568f63f`](https://github.com/stdlib-js/stdlib/commit/568f63f8c107f330a9ee9f6754b01d97d9642c8a) - **refactor:** use ndarray defaults _(by Athan Reines)_
-   [`901dc93`](https://github.com/stdlib-js/stdlib/commit/901dc93c3954e048073b711818553f2a065476f1) - **feat:** add `isNumericDataType` to namespace _(by Athan Reines)_
-   [`c326c3f`](https://github.com/stdlib-js/stdlib/commit/c326c3fe89ba54c362395aa53e442ec70a2ad69d) - **feat:** add `ndarray/base/assert/is-numeric-data-type` _(by Athan Reines)_
-   [`d3d2708`](https://github.com/stdlib-js/stdlib/commit/d3d2708eb6919b2eace1fb6f0fa06afac138f117) - **feat:** add `isComplexFloatingPointDataType` to namespace _(by Athan Reines)_
-   [`7b0d1b0`](https://github.com/stdlib-js/stdlib/commit/7b0d1b09616c4d92e0733564ef3c8b420a9ddb4f) - **feat:** add `ndarray/base/assert/is-complex-floating-point-data-type` _(by Athan Reines)_
-   [`088f3e9`](https://github.com/stdlib-js/stdlib/commit/088f3e9fea4a7090b1c1c09765d264acc832094b) - **feat:** add `isRealFloatingPointDataType` to namespace _(by Athan Reines)_
-   [`41d3972`](https://github.com/stdlib-js/stdlib/commit/41d3972e82c51bdd6522708d9446fce378e30c8a) - **feat:** add `ndarray/base/assert/is-real-floating-point-data-type` _(by Athan Reines)_
-   [`b4e24c3`](https://github.com/stdlib-js/stdlib/commit/b4e24c345f1bbff346cd95286bc55cbcbaa6f2c9) - **docs:** fix description _(by Athan Reines)_
-   [`61a6fee`](https://github.com/stdlib-js/stdlib/commit/61a6feec47761cf559d455264a6908a1f4ac545e) - **feat:** add `isFloatingPointDataType` to namespace _(by Athan Reines)_
-   [`31ad686`](https://github.com/stdlib-js/stdlib/commit/31ad686cf56d70e9cd1d24043330eb3f4a688684) - **feat:** add `ndarray/base/assert/is-floating-point-data-type` _(by Athan Reines)_
-   [`f1b2025`](https://github.com/stdlib-js/stdlib/commit/f1b20259563e3e94ef269e3c98cec028af4e87ae) - **feat:** add `isIntegralDataType` to namespace _(by Athan Reines)_
-   [`e2f9bb3`](https://github.com/stdlib-js/stdlib/commit/e2f9bb3c9d922cddeb3bbdac52744c46f4fa6186) - **feat:** add `ndarray/base/assert/is-integral-data-type` _(by Athan Reines)_
-   [`74d366e`](https://github.com/stdlib-js/stdlib/commit/74d366e11957a3016839fa6836a021f49e2d4337) - **feat:** add `isUnsignedIntegerDataType` to namespace _(by Athan Reines)_
-   [`f2fd134`](https://github.com/stdlib-js/stdlib/commit/f2fd1344eee163ede1839e2be9a537be2d4ec240) - **feat:** add `ndarray/base/assert/is-unsigned-integer-data-type` _(by Athan Reines)_
-   [`35dc02a`](https://github.com/stdlib-js/stdlib/commit/35dc02a0c40af961cfe20e14e4ceddaa4012bc4d) - **feat:** add `isSignedIntegerDataType` to namespace _(by Athan Reines)_
-   [`063b647`](https://github.com/stdlib-js/stdlib/commit/063b6475df8c93d7b199e77b28325928e960e18b) - **feat:** add `ndarray/base/assert/is-signed-integer-data-type` _(by Athan Reines)_
-   [`8fa429a`](https://github.com/stdlib-js/stdlib/commit/8fa429ae2ad40fcf40be3c65c7f8fe4af0bf5ca3) - **refactor:** use array utility to perform iteration _(by Athan Reines)_
-   [`99146bb`](https://github.com/stdlib-js/stdlib/commit/99146bb9777c1c042d95f68494c9fb4f9377e651) - **feat:** add support for returning a subset of data types _(by Athan Reines)_
-   [`9363dc3`](https://github.com/stdlib-js/stdlib/commit/9363dc3376fcb9ba18d181716fae8fbb731771bd) - **feat:** add `get` method for retrieving a single default setting _(by Athan Reines)_
-   [`3556d4e`](https://github.com/stdlib-js/stdlib/commit/3556d4e588a0840c788c02b357a7b8d87e575f78) - **feat:** add `defaults` to namespace _(by Athan Reines)_
-   [`35de20d`](https://github.com/stdlib-js/stdlib/commit/35de20d9359f2497eb0527c7cd99778dd7bff038) - **feat:** add `ndarray/defaults` _(by Athan Reines)_
-   [`6ca0ecb`](https://github.com/stdlib-js/stdlib/commit/6ca0ecb07f89d0ff6041ac2d2cb4a91cdad0059d) - **feat:** add policy APIs to namespace _(by Athan Reines)_
-   [`c0d63fe`](https://github.com/stdlib-js/stdlib/commit/c0d63fe91fe1de62e13334ade3bb157aa3ccdb4a) - **feat:** add `ndarray/base/output-policy-resolve-enum` _(by Athan Reines)_
-   [`375a3e8`](https://github.com/stdlib-js/stdlib/commit/375a3e851b300eb1b936520f43e6d303c253ba26) - **feat:** add `ndarray/base/output-policy-resolve-str` _(by Athan Reines)_
-   [`144d739`](https://github.com/stdlib-js/stdlib/commit/144d7393381f2430219962e39287792bf69374b8) - **feat:** add `ndarray/base/output-policy-enum2str` _(by Athan Reines)_
-   [`66e4d33`](https://github.com/stdlib-js/stdlib/commit/66e4d331999220774c45c093900470e88fb6953a) - **feat:** add `ndarray/base/output-policy-str2enum` _(by Athan Reines)_
-   [`fe527ef`](https://github.com/stdlib-js/stdlib/commit/fe527ef22a44592d7eaa0adbded47730248eaa74) - **fix:** fix require path _(by Athan Reines)_
-   [`a3a7a45`](https://github.com/stdlib-js/stdlib/commit/a3a7a4579edeb83503df22604e0ee47b60184ad3) - **feat:** add `ndarrayOutputDataTypePolicies` to namespace _(by Athan Reines)_
-   [`5954cd5`](https://github.com/stdlib-js/stdlib/commit/5954cd5b913c6d3b2d05c0bb07b607c885d6e5af) - **feat:** add `ndarray/output-dtype-policies` _(by Athan Reines)_
-   [`00b4630`](https://github.com/stdlib-js/stdlib/commit/00b46302fa85b4a133c2b93d13ac4cedd427bc11) - **feat:** add `emptyLike` to namespace _(by Athan Reines)_
-   [`9f1c2f3`](https://github.com/stdlib-js/stdlib/commit/9f1c2f30fd1fc23c8159c2d8df5df0f14b679ce8) - **feat:** add `ndarray/base/empty-like` _(by Athan Reines)_
-   [`aeca0a6`](https://github.com/stdlib-js/stdlib/commit/aeca0a63fed9aaff133ad6b93e10c7cdadc6c5cd) - **docs:** update note _(by Athan Reines)_
-   [`33e76ef`](https://github.com/stdlib-js/stdlib/commit/33e76efad5564bbd2455f492c34b04a4fbfc8988) - **feat:** add `empty` to namespace _(by Athan Reines)_
-   [`c593502`](https://github.com/stdlib-js/stdlib/commit/c593502093613634a80bdb6c6806b8d2477d17d4) - **feat:** add `ndarray/base/empty` _(by Athan Reines)_
-   [`3da30d7`](https://github.com/stdlib-js/stdlib/commit/3da30d74baf9e5ee13c299cf33a767fd071f1694) - **feat:** add `ndemptyLike` to namespace _(by Athan Reines)_
-   [`561a9ea`](https://github.com/stdlib-js/stdlib/commit/561a9ea36c1300678da980b4740f78d71a49c0ba) - **feat:** add `ndarray/empty-like` _(by Athan Reines)_
-   [`9fac15c`](https://github.com/stdlib-js/stdlib/commit/9fac15ccfdf4b3b1b5b92442e56b077c6b69fa42) - **docs:** remove unsupport option _(by Athan Reines)_
-   [`99d42a5`](https://github.com/stdlib-js/stdlib/commit/99d42a595b0466f36293718bd7be43bf01edc5ed) - **test:** add `binary` dtype tests _(by Athan Reines)_
-   [`06712ce`](https://github.com/stdlib-js/stdlib/commit/06712ce614899b7bf573e6323532a48a452526fe) - **fix:** fix package name and keywords _(by Athan Reines)_
-   [`8306cb9`](https://github.com/stdlib-js/stdlib/commit/8306cb9fedf86eb1d090149e4beed3d23fdee4b0) - **feat:** add `ndempty` to namespace _(by Athan Reines)_
-   [`910fed5`](https://github.com/stdlib-js/stdlib/commit/910fed5f346f7d5ac2d94a41e50c9eff2219518e) - **feat:** add `ndarray/empty` _(by Athan Reines)_
-   [`e618407`](https://github.com/stdlib-js/stdlib/commit/e618407f673288e8aa303b5db6bd316c6f130762) - **feat:** add support for additional ndarray constructor options _(by Athan Reines)_
-   [`7d8e9d6`](https://github.com/stdlib-js/stdlib/commit/7d8e9d6d338ec41ec789713799cda27a0d4a9c1d) - **test:** add option validation tests and document options _(by Athan Reines)_
-   [`78cb6e3`](https://github.com/stdlib-js/stdlib/commit/78cb6e35c41caff418a7dde7759a311dd35bb407) - **feat:** add support for additional ndarray constructor options _(by Athan Reines)_
-   [`e6f07c9`](https://github.com/stdlib-js/stdlib/commit/e6f07c9d9f62d9928698f74ce892955ebc78b741) - **bench:** fix options argument _(by Athan Reines)_
-   [`f07f1ce`](https://github.com/stdlib-js/stdlib/commit/f07f1cedbfa64e81f21fcea8bb4e7ccbc67bde35) - **feat:** add ndarray option support to `ndarray/from-scalar` _(by Athan Reines)_
-   [`171fc57`](https://github.com/stdlib-js/stdlib/commit/171fc571b800ceb803d7d925cd871fc9bbcd7e8c) - **feat:** add support for providing `order` argument _(by Athan Reines)_
-   [`dace169`](https://github.com/stdlib-js/stdlib/commit/dace169a8a53022f0ffcabf4084f61a7f0f49a8f) - **docs:** update namespace table of contents [(#986)](https://github.com/stdlib-js/stdlib/pull/986) _(by stdlib-bot, Athan Reines)_
-   [`e34d9a0`](https://github.com/stdlib-js/stdlib/commit/e34d9a09e864d8f25460974f6e3e4eb3b03ea6a2) - **docs:** update namespace TypeScript declarations [(#984)](https://github.com/stdlib-js/stdlib/pull/984) _(by stdlib-bot, Athan Reines)_
-   [`54cafbf`](https://github.com/stdlib-js/stdlib/commit/54cafbf8e5253b2be8816446a7b850cc6a8ada30) - **docs:** add notes _(by Athan Reines)_
-   [`3c02553`](https://github.com/stdlib-js/stdlib/commit/3c025537f1151a7aa31eaea2be86e994628907f3) - **docs:** fix description _(by Athan Reines)_
-   [`0661629`](https://github.com/stdlib-js/stdlib/commit/06616293c16e65f85a2b9b72fc9e036e20cff6ab) - **feat:** add `broadcastScalar` to namespace _(by Athan Reines)_
-   [`4df8427`](https://github.com/stdlib-js/stdlib/commit/4df84275bcd530d638f053f25f2f4f7dcd27ee98) - **docs:** fix example _(by Athan Reines)_
-   [`efe7c22`](https://github.com/stdlib-js/stdlib/commit/efe7c226d5fb5ac7fb0c36dec4b5925d4484ee43) - **feat:** add `ndarray/base/broadcast-scalar` _(by Athan Reines)_
-   [`5fda197`](https://github.com/stdlib-js/stdlib/commit/5fda19741c7bb19742c34670494d8d7c907d65b0) - **docs:** update namespace TypeScript declarations [(#977)](https://github.com/stdlib-js/stdlib/pull/977) _(by stdlib-bot, Athan Reines)_
-   [`a3c864c`](https://github.com/stdlib-js/stdlib/commit/a3c864ce071479e85bd3334fffe3ece53cea075e) - **docs:** update namespace table of contents [(#975)](https://github.com/stdlib-js/stdlib/pull/975) _(by stdlib-bot, Athan Reines)_
-   [`1c450ba`](https://github.com/stdlib-js/stdlib/commit/1c450ba6f265f5160dd66a0638efcc8899fc119a) - **feat:** add `ndarray2array` to namespace _(by Athan Reines)_
-   [`cf7c497`](https://github.com/stdlib-js/stdlib/commit/cf7c4978afd11bd988e8bb9cd2d138df357997e2) - **feat:** add `ndarray/to-array` _(by Athan Reines)_
-   [`bfaff0d`](https://github.com/stdlib-js/stdlib/commit/bfaff0d60a7cbc3f0f067d479d68ebd634fb9a5c) - **docs:** fix grammar in comments _(by Athan Reines)_
-   [`3b85626`](https://github.com/stdlib-js/stdlib/commit/3b85626ca3e81438fa113ee94f78fa2603127702) - **docs:** update namespace table of contents [(#966)](https://github.com/stdlib-js/stdlib/pull/966) _(by stdlib-bot, Athan Reines)_
-   [`8953419`](https://github.com/stdlib-js/stdlib/commit/89534192da77bc7d8765012acb6199fab49c50d2) - **docs:** fix comments _(by Athan Reines)_
-   [`48f86bd`](https://github.com/stdlib-js/stdlib/commit/48f86bd9e771b715c09a409573b96e8c3c9bf511) - **docs:** update comment _(by Athan Reines)_
-   [`eabd48c`](https://github.com/stdlib-js/stdlib/commit/eabd48caae18191fd18d6661a1d1e9d3daaa8edc) - **docs:** fix comments _(by Athan Reines)_
-   [`9800cc4`](https://github.com/stdlib-js/stdlib/commit/9800cc4f8df8d96db8bac00b51ae1491fa579666) - **feat:** add `nullary` to namespace _(by Athan Reines)_
-   [`28c87ca`](https://github.com/stdlib-js/stdlib/commit/28c87ca422d9953a5d5ee583e904b24d66e59682) - **feat:** add `ndarray/base/nullary` _(by Athan Reines)_
-   [`f290865`](https://github.com/stdlib-js/stdlib/commit/f29086561a2be3125ceac5a4f98b81b30065bf67) - **style:** add missing space _(by Athan Reines)_
-   [`c503012`](https://github.com/stdlib-js/stdlib/commit/c50301205c0ef890c7c446a930faa922db444b97) - **style:** fix indentation _(by Athan Reines)_
-   [`7974538`](https://github.com/stdlib-js/stdlib/commit/79745389154e682f111d371a13870f54cabe6297) - **docs:** fix example requires _(by Athan Reines)_
-   [`9936867`](https://github.com/stdlib-js/stdlib/commit/99368675b7c86eb3c858cb578575bca34250b4c7) - **refactor:** add shebang to script _(by Athan Reines)_
-   [`1982cd2`](https://github.com/stdlib-js/stdlib/commit/1982cd225f5970145499c1746ce04e6f5b5fa064) - **docs:** fix variable name _(by Athan Reines)_
-   [`4e94bf0`](https://github.com/stdlib-js/stdlib/commit/4e94bf079c6677f10e5ea1f4eaca93dc52dac8f3) - **feat:** add `binaryLoopOrder` to namespace _(by Athan Reines)_
-   [`d151153`](https://github.com/stdlib-js/stdlib/commit/d151153ac4aced58a04e795607000b7138feb05d) - **feat:** add `ndarray/base/binary-loop-interchange-order` _(by Athan Reines)_
-   [`0ac8825`](https://github.com/stdlib-js/stdlib/commit/0ac88258a1b720982b47661c5ddeb5a932cf56d4) - **feat:** add `binaryBlockSize` to namespace _(by Athan Reines)_
-   [`2600d28`](https://github.com/stdlib-js/stdlib/commit/2600d28341fe75b74e3ab7c02779ee856d0d53ad) - **feat:** add `ndarray/base/binary-tiling-block-size` _(by Athan Reines)_
-   [`64a7e92`](https://github.com/stdlib-js/stdlib/commit/64a7e9272da47f0b0a7afd8a5f4d5be613cbfb8d) - **fix:** add missing variable declaration _(by Athan Reines)_
-   [`924b525`](https://github.com/stdlib-js/stdlib/commit/924b52594f4b21b42eb4fa3d40c6d36ea97f1723) - **docs:** fix typo _(by Athan Reines)_
-   [`80b8444`](https://github.com/stdlib-js/stdlib/commit/80b8444ae4991062d8961b2a020d24c2fe7a8a48) - **docs:** fix typo _(by Athan Reines)_
-   [`8078b8c`](https://github.com/stdlib-js/stdlib/commit/8078b8c58eedf23e46e5f9083053b6db52514641) - **docs:** fix typo _(by Athan Reines)_
-   [`5b98beb`](https://github.com/stdlib-js/stdlib/commit/5b98beb85e5468e604175c8140bef795a92686a3) - **docs:** update namespace table of contents [(#953)](https://github.com/stdlib-js/stdlib/pull/953) _(by stdlib-bot, Athan Reines)_
-   [`e8775fc`](https://github.com/stdlib-js/stdlib/commit/e8775fcbe3617b9013bd1cea74d7f70aa2669ab4) - **feat:** update namespace TypeScript declarations [(#951)](https://github.com/stdlib-js/stdlib/pull/951) _(by stdlib-bot, Athan Reines)_
-   [`6b7c54d`](https://github.com/stdlib-js/stdlib/commit/6b7c54dd2aa970a48a5f73d89c160c7ab6b6ba28) - **feat:** add `nullaryLoopOrder` to namespace _(by Athan Reines)_
-   [`45b2ba9`](https://github.com/stdlib-js/stdlib/commit/45b2ba9a82ac496a9c00c697839453cd2aef285a) - **feat:** add `@stdlib/ndarray/base/nullary-loop-interchange-order` _(by Athan Reines)_
-   [`99b2138`](https://github.com/stdlib-js/stdlib/commit/99b2138aa1168adc84815286ccb1dd8cdb8208f5) - **docs:** update description _(by Athan Reines)_
-   [`8df288a`](https://github.com/stdlib-js/stdlib/commit/8df288ad176e2b374f61112a37091b47462f0ec5) - **docs:** fix comment _(by Athan Reines)_
-   [`760a0a1`](https://github.com/stdlib-js/stdlib/commit/760a0a1aab281e0a1b043b526eac9592551cffb8) - **feat:** add `nullaryBlockSize` to namespace _(by Athan Reines)_
-   [`0ed2dc6`](https://github.com/stdlib-js/stdlib/commit/0ed2dc6083a20d0f90e653191778da2a9ddf9105) - **feat:** add `@stdlib/ndarray/base/nullary-tiling-block-size` _(by Athan Reines)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 3 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Dan Rose
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.0.13">

## 0.0.13 (2021-08-22)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.12">

## 0.0.12 (2021-07-10)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.11">

## 0.0.11 (2021-07-07)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.10">

## 0.0.10 (2021-06-29)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.9">

## 0.0.9 (2021-06-27)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.8">

## 0.0.8 (2021-06-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.7">

## 0.0.7 (2021-06-15)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.6">

## 0.0.6 (2021-06-15)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.5">

## 0.0.5 (2021-06-13)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.4">

## 0.0.4 (2021-06-12)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.3">

## 0.0.3 (2021-06-12)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.2">

## 0.0.2 (2021-06-10)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.1">

## 0.0.1 (2021-06-10)

No changes reported for this release.

</section>

<!-- /.release -->

