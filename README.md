# Ray Tracing

C++で実装した、小さなレイトレーシング（パストレーシング寄りの再帰トレース）プログラムです。
外部ライブラリは使わず、標準ライブラリのみで書いています。

![Mirror Ball](image.png)

## 描画内容

- 鏡面の球（半径 1.0、中心 `(0, 1, 0)`、白色・mirror マテリアル）
- 地面としての大きな球（半径 1000、中心 `(0, -1000, 0)`、緑系・diffuse マテリアル）
- 空はレイの向きに応じたグラデーション

## 実装していること

- `Vec3` / `Ray` / `Sphere` / `RGB` を自前のヘッダで実装
- 球との交差判定（二次方程式の判別式による `Sphere::hit`）
- マテリアルは 2 種類
  - **diffuse**: 交点の法線方向へ、単位球内のランダムベクトルで散乱
  - **mirror**: `reflect()` による鏡面反射
- 再帰トレース `trace()` で反射・散乱を追跡
- アンチエイリアシング相当の多重サンプリング: **100 samples / pixel**、画素内でランダムにジッタ
- 解像度: **1280 × 720** 固定（`main.cpp` の `width` / `height` で変更可）
- 進捗を標準エラーにパーセント表示

## ビルドと実行

### Visual Studio（推奨）

1. `RayTracing.sln` を開く
2. ビルドして実行する

実行すると標準出力に PPM（P3 形式）が出力されるので、ファイルへリダイレクトしてください。

```bat
RayTracing.exe > image.ppm
```

### コマンドライン（g++ の例）

```sh
g++ -O2 -std=c++17 main.cpp -o raytracing
./raytracing > image.ppm
```

出力された `image.ppm` は PPM 対応のビューアで開けます。リポジトリ内の `image.ppm` / `image.png` が実行結果のサンプルです。

> 注意: 乱数は実行時の時刻で初期化しているため、拡散反射のサンプリング結果は実行ごとに少しずつ変わります。1280×720 × 100サンプルは CPU では時間がかかります。

## ファイル構成

| ファイル | 内容 |
|---|---|
| `main.cpp` | カメラ、シーン設定、サンプリングと出力、再帰トレース |
| `Vec3.h` | 3次元ベクトル、内積・外積、正規化、反射 |
| `Ray.h` | レイ（始点＋方向） |
| `Sphere.h` | 球、マテリアル（diffuse / mirror）、交差判定 |
| `HitPoint.h` | 交点情報（t、位置、法線） |
| `RGB.h` | 色 |

## 参考

Reference: [_Ray Tracing in One Weekend_](https://raytracing.github.io/books/RayTracingInOneWeekend.html)
