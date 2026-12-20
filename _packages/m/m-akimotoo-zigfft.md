---
title: zigfft
description: ""
license: ""
author: M-AKIMOTOO
author_github: M-AKIMOTOO
repository: https://github.com/M-AKIMOTOO/zigfft
keywords:
  - fft
  - signal-processing
date: 2026-08-11
updated_at: 2026-08-11T18:51:13+00:00
last_sync: 2026-08-11T18:51:13Z
package_kind: hybrid
has_library: true
has_binary: true
has_distributable_binary: true
binary_count: 4
distributable_binary_count: 4
multiple_binaries: true
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/M-AKIMOTOO/zigfft/
---

# ZigFFT

外部 C ライブラリに依存しない pure Zig の power-of-two FFT ライブラリです。
`f64` / `f32`、1D / 2D、C2C、R2C/C2R、R2R を扱えます。

## 機能

- 1D C2C: `fft`, `ifft`, `complex2complex`, `Plan`
- 1D R2C/C2R: `r2c`, `c2r`, `real2complex`, `complex2real`, `RealPlan`
- 1D R2R: `r2r`, `ir2r`, `R2RPlan`
- 2D C2C: `fft2d`, `ifft2d`, `Plan2D`
- 2D R2C/C2R: `r2c2d`, `c2r2d`, `RealPlan2D`
- 2D R2R: `r2r2d`, `ir2r2d`, `R2RPlan2D`
- 非等間隔変換: `nufft1`, `nufft2`, `NufftPlan`
- 内部並列: `ThreadedPlan`、`ThreadedPlan2D`、`ThreadedRealPlan`、`ThreadedR2RPlan`
- butterfly: `.radix2`, `.radix4`, `.radix2_radix4`, `.automatic`
- `Complex64` (`2 x f32`) / `Complex128` (`2 x f64`) の compile-time 自動判定
- 互換 API: `Complex32` / `Complex` と関数名の `32` suffix
- target CPU に応じた AVX2/FMA、AVX-512、NEON、scalar backend 選択
- 実行時 Plan と compile-time `StaticPlan`

R2R は離散 Hartley 変換（DHT）です。実数だけで FFT と同等の周波数情報を
保持し、同じ変換が逆変換にもなります。

全変換の長さは 2 の冪です。純粋な `.radix4` を選ぶ C2C の長さは 4 の冪で
なければなりません。R2C の内部 FFT 長は `n / 2` なので、純 radix-4 R2C
では `n / 2` が 4 の冪である必要があります。

## ソース構成

```text
src/
  root.zig      公開 API と便利関数
  types.zig     Direction、Algorithm、Error、サイズ検証
  complex.zig   f64/f32 複素数型
  cpu.zig       compile-time CPU feature 判定
  fft1d.zig     1D C2C と radix butterfly
  real1d.zig    1D R2C/C2R
  fft2d.zig     2D C2C と R2C/C2R
  hartley.zig   1D/2D R2R Hartley 変換
  parallel.zig  1D/2D C2C の pure Zig thread backend
  parallel_real.zig  1D/2D R2C/C2R・R2R thread backend
  nufft.zig    Gaussian gridding NUFFT Type 1/2
  tests.zig     数値照合と往復テスト
  main.zig      benchmark
```

## 1D C2C

```zig
const zigfft = @import("zigfft");

var data: [1024]zigfft.Complex128 = undefined;

var forward = try zigfft.Plan.initWithAlgorithm(
    allocator,
    data.len,
    .forward,
    .radix2_radix4,
);
defer forward.deinit();
try forward.execute(&data);

var inverse = try zigfft.Plan.init(allocator, data.len, .inverse);
defer inverse.deinit();
try inverse.execute(&data);
```

便利関数は要素型を自動判定します。同じ `fft` で両精度を使用できます。

```zig
var bins64: [1024]zigfft.Complex64 = undefined;
var bins128: [1024]zigfft.Complex128 = undefined;
try zigfft.fft(allocator, &bins64);  // f32 SIMD backend
try zigfft.fft(allocator, &bins128); // f64 SIMD backend
```

Plan 型も `PlanFor(@TypeOf(data[0]))` で選択できます。判定は compile-time なので
runtime branch のコストはありません。

サイズが compile-time に決まる場合は allocation のない静的 Plan も使えます。

```zig
zigfft.StaticPlanWithAlgorithm(1024, .forward, .radix2).execute(&data);
```

## 明示的な変換名

短い FFT/IFFT 名に加えて、変換方向を引数で渡す API も用意しています。
`complex2complex` は `.forward` または `.inverse`、実数変換は `real2complex` /
`complex2real` を使用します。いずれも正規化なしです。

```zig
try zigfft.complex2complex(allocator, &complex_data, .forward);
try zigfft.real2complex(allocator, &real_data, &spectrum);
try zigfft.complex2real(allocator, &spectrum, &real_data);
```

実数 FFT は実数サンプルを隣接する複素数へ pack して `n / 2` 点の C2C を
実行します。実数変換の後処理は対称な周波数ビンを組にして計算し、同じ回転因子を
使います。小さい C2C Plan は swap 表を必要な要素数で確保します。大きな変換では
タイルごとに並べ替え、Plan にはタイルの行オフセットを保持します。

## Python

NumPy 用の薄い wrapper は `ctypes` だけで、C 拡張や pybind11 に依存しません。

```sh
zig build python-lib
python -m pip install -e . --no-deps
```

```python
import zigfft

y = zigfft.fft(x)       # C2C, complex64/complex128 を自動判定
z = zigfft.rfft(real)   # R2C
x2 = zigfft.irfft(z)    # C2R、逆変換は unnormalized
```

`ifft` / `irfft` は Zig 本体と同じく unnormalized なので、往復後に `n` で割ります。
radix を指定する場合は `algorithm="radix2"`、`"radix4"`、または
`"radix2_radix4"` を渡します。native library の場所は `ZIGFFT_LIBRARY` でも指定できます。

2D も同じ薄い API です。入力は NumPy の C-contiguous な row-major AoS 配列です。

```python
y = zigfft.fft2(x)                 # complex64/complex128 -> 同じ shape
x2 = zigfft.ifft2(y) / x.size      # inverse は unnormalized
s = zigfft.rfft2(real_image)       # shape: (rows, cols // 2 + 1)
r = zigfft.irfft2(s, shape=real_image.shape) / real_image.size
```

`fft2` / `ifft2` は安全のため通常は入力を 1 個コピーします。入力を破壊してよければ
`overwrite=True` でそのコピーを省けます。`fft_soa(real, imag)` と `fft2_soa(real, imag)`
も用意していますが、内部カーネルは AoS (`complex64` / `complex128`) なので、SoA 入力は
1 回だけ AoS に pack されます。最小 RAM と最高速度が必要なら AoS を推奨します。

2D Plan は行 FFT、tile 化 transpose、列 FFT の順で動きます。C2C は入力と同じ大きさの
transpose work buffer を 1 個持ちます。R2C/C2R は半スペクトル大の buffer を 1 個共有し、
C2R 用に最大 16 行（f64）または 32 行（f32）の作業領域を持ちます。

## 1D R2C/C2R

R2C の出力長は `n / 2 + 1` です。

```zig
var input: [1024]f64 = undefined;
var spectrum: [1024 / 2 + 1]zigfft.Complex = undefined;
var recovered: [1024]f64 = undefined;

var plan = try zigfft.RealPlan.init(allocator, input.len);
defer plan.deinit();
try plan.executeR2C(&input, &spectrum);
try plan.executeC2R(&spectrum, &recovered);
```

## 2D

2D データは row-major の一次元 slice で渡します。C2C は `rows * cols` 要素、
R2C の出力 shape は `rows x (cols / 2 + 1)` です。

```zig
const rows = 256;
const cols = 512;
var image: [rows * cols]f64 = undefined;
var spectrum: [rows * (cols / 2 + 1)]zigfft.Complex = undefined;

var plan = try zigfft.RealPlan2D.init(allocator, rows, cols);
defer plan.deinit();
try plan.executeR2C(&image, &spectrum);
try plan.executeC2R(&spectrum, &image);
```

## 非等間隔データ（NUFFT）

`nufft1`は非等間隔位置の複素サンプルから等間隔のFourier modeを計算します。
位置はラジアンで指定し、`2π`周期として扱います。入力点数とmode数はpower-of-twoで
ある必要はありません。内部ではoversampled Gaussian griddingと既存のSIMD FFTを
使用し、直接和の`O(NM)`ではなく、おおむね`O(N + M log M)`で計算します。

```zig
const positions = [_]f64{ -2.7, -1.1, -0.2, 0.8, 2.4 }; // 非等間隔
const samples = [_]zigfft.Complex128{
    .{ .re = 1.0, .im = 0.0 },
    .{ .re = 0.2, .im = -0.3 },
    .{ .re = -0.7, .im = 0.5 },
    .{ .re = 0.1, .im = 0.9 },
    .{ .re = 0.4, .im = -0.2 },
};
var modes: [17]zigfft.Complex128 = undefined;
try zigfft.nufft1(allocator, &positions, &samples, &modes);
```

modeはcentered orderで、`modes[i]`の波数は
`k = i - floor(modes.len / 2)`です。Type 1の符号は`exp(-i k x)`です。

`nufft2`は逆方向の評価を行い、等間隔modeから指定した非等間隔位置での値を求めます。
符号は`exp(+i k x)`です。FFT/IFFTのような正規化係数は付けません。

```zig
var evaluated: [positions.len]zigfft.Complex128 = undefined;
try zigfft.nufft2(allocator, &modes, &positions, &evaluated);
```

繰り返し実行ではPlanを再利用するとallocationとtwiddle生成を省略できます。

```zig
var plan = try zigfft.NufftPlan.initWithTolerance(allocator, modes.len, 1.0e-10);
defer plan.deinit();
try plan.executeType1(&positions, &samples, &modes);
try plan.executeType2(&modes, &positions, &evaluated);
```

`NufftPlan32`は`f32`/`Complex64`用です。Type 3（入力位置と出力周波数の両方が
非等間隔）は別アルゴリズムとなるため、現在は未実装です。
指定可能なtoleranceはf64で`1e-14`以上、f32で`1e-7`以上かつ、どちらも`1`未満です。

## 内部並列

外部 thread library は不要です。`std.Thread`、atomic barrier、Linuxではfutexを使用します。
thread数を省略すると利用可能CPU数から最大8 threadsを選び、小サイズでは自動的に
single-thread Planへfallbackします。

```zig
var plan = try zigfft.ThreadedPlan.init(allocator, n, .forward);
defer plan.deinit();
try plan.execute(data);

var plan4 = try zigfft.ThreadedPlan.initWithThreads(allocator, n, .forward, 4);
defer plan4.deinit();
try plan4.execute(data);
```

Linuxのhybrid CPUではCPU IDを指定してP-core/E-core混在を避けられます。呼出threadの
元のaffinityは`execute`終了時に復元されます。他のtargetでは同じAPIがthread数指定
として動作し、affinity固定だけがno-opになります。

```zig
const performance_cpus = [_]usize{ 0, 2, 4, 6, 8, 10 };
var pinned = try zigfft.ThreadedPlan.initWithAffinity(
    allocator,
    n,
    .forward,
    &performance_cpus,
);
defer pinned.deinit();
try pinned.execute(data);
```

`initWithAffinity`は2D、real、Hartleyの各ThreadedPlanにも用意されています。

2D C2Cには`ThreadedPlan2D`、実数変換には`ThreadedRealPlan` /
`ThreadedRealPlan2D`、Hartley変換には`ThreadedR2RPlan` /
`ThreadedR2RPlan2D`を使用します。すべてComplex64/128相当の`32`版もあります。

worker threadは1回の`execute`中ですべてのFFT stageを処理し、stageごとのthread生成は
行いません。Linuxでは1D/2DともPlan初期化時にworker poolを作り、`execute`間で再利用
します。仕事待ちはfutexでsleepするため、未使用時にCPUを消費しません。他のtargetでは
`execute`ごとにworkerを生成します。Linux では stage 間の同期待ちが続く場合も futex で
worker を休止します。小サイズにはsingle-thread fallbackを使います。
同じThreadedPlan instanceの同時実行はできません。

1D の `ThreadedRealPlan` は実数を pack し、長さ `n / 2` の C2C とワーカープールを
順逆両方で共有します。実数の pack とスペクトルの再構成も各ワーカーで分担します。
2D の実数並列変換と並列 Hartley 変換は full-complex 作業領域を使用します。

## 正規化

FFT/IFFT と Hartley 変換は unnormalized です。往復後は次で割ります。

- 1D: `n`
- 2D: `rows * cols`

## package から使う

利用側の `build.zig` で module を追加します。

```zig
const zigfft_mod = b.dependency("zigfft", .{
    .target = target,
    .optimize = optimize,
}).module("zigfft");

exe.root_module.addImport("zigfft", zigfft_mod);
```

## コマンド

```sh
zig build test
zig build examples
zig build -Dcpu=native --release=fast run -- 1048576 20
zig build -Dcpu=native fftw-compare -- 1048576 10
```

`fftw-compare` だけは比較対象として system FFTW をリンクします。ライブラリ本体と
通常の test/example/benchmark は pure Zig で、C ABI や外部 FFT を使用しません。
`fftw-compare` は system FFTW libraries がある環境でのみ実行でき、FFT 入力を
反復ごとに復元して 7 バッチの中央値を表示します。CPU 番号を固定した affinity は使いません。

### CPU に合わせたビルドとベンチマーク

macOS、Windows 11、Ubuntu、Rocky Linux では、それぞれ実行するマシン上で次のように
ビルドすると、Zig がその CPU の命令セットを使うバイナリを生成します。

```sh
zig build -Dcpu=native --release=fast
./zig-out/bin/zigfft-bench 8192 50 automatic
```

PowerShell では次のように実行します。

```powershell
zig build -Dcpu=native --release=fast
.\zig-out\bin\zigfft-bench.exe 8192 50 automatic
```

Apple Silicon では ARM64/NEON、Intel/AMD x86-64 では CPU がサポートする x86 SIMD を選びます。CPU 機能は
ビルド時に決まるため、`native` ビルドした実行ファイルや Python 用共有ライブラリを、
異なる命令セットの CPU に配布しないでください。配布用には対象 CPU の互換ベースラインで
ビルドするか、CPU 別に成果物を用意します。OS ごとの FFT 実装ではなく、同じ Zig の
カーネルを各 OS/CPU ターゲット向けにコンパイルします。実機計測を確認したのは現時点で
Ubuntu 上の Intel Core i7-12700H です。Windows/macOS/Rocky Linux や ARM CPU の性能は、
それぞれの実機で同じベンチマークを実行して比較してください。

x86-64 で generic と host-specific build を比較する場合は、同じコマンドをそれぞれの
ビルド後に実行します。

```sh
zig build -Dcpu=x86_64 --release=fast
./zig-out/bin/zigfft-bench 65536 50 automatic
zig build -Dcpu=native --release=fast
./zig-out/bin/zigfft-bench 65536 50 automatic
```

ベンチマークの引数は `zigfft-bench [長さ] [反復数] [algorithm]` です。algorithm は
C2C に適用し、`automatic`、`radix2`、`radix4`、`radix2_radix4` を指定できます。R2C/C2R は
packed real 用の automatic 経路を測定します。同じ条件で C2C アルゴリズムを比較する例:

```sh
zig-out/bin/zigfft-bench 16384 50 radix2
zig-out/bin/zigfft-bench 16384 50 radix4
zig-out/bin/zigfft-bench 16384 50 radix2_radix4
```

`radix4` は 4 の冪の長さだけに使えます。測定は各反復の時間を 7 バッチ取り、その中央値を
表示します。C2C は FFT ごとに入力を復元し、復元の時間は計測から除外します。表示する
GFLOP/s は C2C を `5N log2(N)`、R2C/C2R を `2.5N log2(N)` と置いた概算で、CPU の実命令数や
全ライブラリ間で厳密に比較できる FLOP 数ではありません。
