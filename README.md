# FFmpeg 多平台自动构建

基于 GitHub Actions 的 FFmpeg 自动交叉编译, 类似 [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds), 同时覆盖 **Android NDK** 与 **Linux musl** 两大平台。

> 本 README 由 CI 在每次发布后自动更新, 文件大小为当前 Release 实际值。

按 **平台(架构)** 分组, 组内按 **版本** 折叠, 点击展开查看文件。

## 下载索引

<details>
<summary><b>Android (arm64-v8a)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-android-arm64-v8a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-arm64-v8a-ultimate.zip) | 158.3 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-arm64-v8a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-arm64-v8a-ultimate-binonly.zip) | 53.3 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-android-arm64-v8a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-arm64-v8a-full.zip) | 100.2 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-arm64-v8a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-arm64-v8a-full-binonly.zip) | 41.5 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-android-arm64-v8a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-arm64-v8a-minimal.zip) | 35.9 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-arm64-v8a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-arm64-v8a-minimal-binonly.zip) | 21.3 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-android-arm64-v8a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-arm64-v8a-ultimate.zip) | 157.3 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-android-arm64-v8a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-arm64-v8a-ultimate-binonly.zip) | 52.6 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-android-arm64-v8a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-arm64-v8a-full.zip) | 99.1 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-android-arm64-v8a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-arm64-v8a-full-binonly.zip) | 40.9 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-android-arm64-v8a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-arm64-v8a-minimal.zip) | 34.9 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-android-arm64-v8a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-arm64-v8a-minimal-binonly.zip) | 20.7 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-android-arm64-v8a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-arm64-v8a-ultimate.zip) | 156.7 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-android-arm64-v8a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-arm64-v8a-ultimate-binonly.zip) | 52.2 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-android-arm64-v8a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-arm64-v8a-full.zip) | 98.5 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-android-arm64-v8a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-arm64-v8a-full-binonly.zip) | 40.5 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-android-arm64-v8a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-arm64-v8a-minimal.zip) | 34.4 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-android-arm64-v8a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-arm64-v8a-minimal-binonly.zip) | 20.3 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-android-arm64-v8a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-arm64-v8a-ultimate.zip) | 156.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-android-arm64-v8a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-arm64-v8a-ultimate-binonly.zip) | 52.2 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-android-arm64-v8a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-arm64-v8a-full.zip) | 98.4 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-android-arm64-v8a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-arm64-v8a-full-binonly.zip) | 40.4 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-android-arm64-v8a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-arm64-v8a-minimal.zip) | 34.2 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-android-arm64-v8a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-arm64-v8a-minimal-binonly.zip) | 20.2 MiB |

</details>

</details>

<details>
<summary><b>Android (armeabi-v7a)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-ultimate.zip) | 129.1 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-ultimate-binonly.zip) | 46.6 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-full.zip) | 91.6 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-full-binonly.zip) | 38.9 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-minimal.zip) | 34.2 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-armeabi-v7a-minimal-binonly.zip) | 20.2 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-android-armeabi-v7a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-armeabi-v7a-ultimate.zip) | 128.1 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-android-armeabi-v7a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-armeabi-v7a-ultimate-binonly.zip) | 46.0 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-android-armeabi-v7a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-armeabi-v7a-full.zip) | 90.6 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-android-armeabi-v7a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-armeabi-v7a-full-binonly.zip) | 38.2 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-android-armeabi-v7a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-armeabi-v7a-minimal.zip) | 33.2 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-android-armeabi-v7a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-armeabi-v7a-minimal-binonly.zip) | 19.6 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-android-armeabi-v7a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-armeabi-v7a-ultimate.zip) | 127.5 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-android-armeabi-v7a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-armeabi-v7a-ultimate-binonly.zip) | 45.6 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-android-armeabi-v7a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-armeabi-v7a-full.zip) | 90.1 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-android-armeabi-v7a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-armeabi-v7a-full-binonly.zip) | 37.9 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-android-armeabi-v7a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-armeabi-v7a-minimal.zip) | 32.7 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-android-armeabi-v7a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-armeabi-v7a-minimal-binonly.zip) | 19.3 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-android-armeabi-v7a-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-armeabi-v7a-ultimate.zip) | 127.4 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-android-armeabi-v7a-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-armeabi-v7a-ultimate-binonly.zip) | 45.6 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-android-armeabi-v7a-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-armeabi-v7a-full.zip) | 89.9 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-android-armeabi-v7a-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-armeabi-v7a-full-binonly.zip) | 37.8 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-android-armeabi-v7a-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-armeabi-v7a-minimal.zip) | 32.5 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-android-armeabi-v7a-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-armeabi-v7a-minimal-binonly.zip) | 19.2 MiB |

</details>

</details>

<details>
<summary><b>Android (x86_64)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-android-x86_64-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86_64-ultimate.zip) | 173.5 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-x86_64-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86_64-ultimate-binonly.zip) | 60.3 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-android-x86_64-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86_64-full.zip) | 101.5 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-x86_64-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86_64-full-binonly.zip) | 44.9 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-android-x86_64-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86_64-minimal.zip) | 38.9 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-x86_64-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86_64-minimal-binonly.zip) | 23.1 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-android-x86_64-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86_64-ultimate.zip) | 172.3 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-android-x86_64-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86_64-ultimate-binonly.zip) | 59.6 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-android-x86_64-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86_64-full.zip) | 100.3 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-android-x86_64-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86_64-full-binonly.zip) | 44.2 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-android-x86_64-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86_64-minimal.zip) | 37.8 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-android-x86_64-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86_64-minimal-binonly.zip) | 22.4 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-android-x86_64-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86_64-ultimate.zip) | 171.7 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-android-x86_64-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86_64-ultimate-binonly.zip) | 59.2 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-android-x86_64-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86_64-full.zip) | 99.7 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-android-x86_64-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86_64-full-binonly.zip) | 43.8 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-android-x86_64-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86_64-minimal.zip) | 37.2 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-android-x86_64-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86_64-minimal-binonly.zip) | 22.0 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-android-x86_64-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86_64-ultimate.zip) | 171.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-android-x86_64-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86_64-ultimate-binonly.zip) | 59.1 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-android-x86_64-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86_64-full.zip) | 99.6 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-android-x86_64-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86_64-full-binonly.zip) | 43.7 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-android-x86_64-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86_64-minimal.zip) | 37.1 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-android-x86_64-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86_64-minimal-binonly.zip) | 21.9 MiB |

</details>

</details>

<details>
<summary><b>Android (x86)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-android-x86-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86-ultimate.zip) | 144.9 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-x86-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86-ultimate-binonly.zip) | 54.9 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-android-x86-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86-full.zip) | 91.4 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-x86-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86-full-binonly.zip) | 42.7 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-android-x86-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86-minimal.zip) | 40.0 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-android-x86-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-android-x86-minimal-binonly.zip) | 24.0 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-android-x86-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86-ultimate.zip) | 143.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-android-x86-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86-ultimate-binonly.zip) | 54.1 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-android-x86-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86-full.zip) | 90.1 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-android-x86-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86-full-binonly.zip) | 41.9 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-android-x86-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86-minimal.zip) | 38.7 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-android-x86-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-android-x86-minimal-binonly.zip) | 23.2 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-android-x86-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86-ultimate.zip) | 143.0 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-android-x86-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86-ultimate-binonly.zip) | 53.7 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-android-x86-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86-full.zip) | 89.4 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-android-x86-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86-full-binonly.zip) | 41.5 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-android-x86-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86-minimal.zip) | 38.0 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-android-x86-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-android-x86-minimal-binonly.zip) | 22.8 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-android-x86-ultimate.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86-ultimate.zip) | 142.8 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-android-x86-ultimate-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86-ultimate-binonly.zip) | 53.6 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-android-x86-full.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86-full.zip) | 89.2 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-android-x86-full-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86-full-binonly.zip) | 41.4 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-android-x86-minimal.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86-minimal.zip) | 37.8 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-android-x86-minimal-binonly.zip](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-android-x86-minimal-binonly.zip) | 22.7 MiB |

</details>

</details>

<details>
<summary><b>Linux musl (x86_64)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-musl-x86_64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-x86_64-ultimate.tar.xz) | 88.4 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-x86_64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-x86_64-ultimate-binonly.tar.xz) | 49.3 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-musl-x86_64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-x86_64-full.tar.xz) | 69.4 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-x86_64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-x86_64-full-binonly.tar.xz) | 39.6 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-musl-x86_64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-x86_64-minimal.tar.xz) | 32.7 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-x86_64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-x86_64-minimal-binonly.tar.xz) | 21.0 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-musl-x86_64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-x86_64-ultimate.tar.xz) | 87.7 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-musl-x86_64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-x86_64-ultimate-binonly.tar.xz) | 48.7 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-musl-x86_64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-x86_64-full.tar.xz) | 68.3 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-musl-x86_64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-x86_64-full-binonly.tar.xz) | 39.2 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-musl-x86_64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-x86_64-minimal.tar.xz) | 31.9 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-musl-x86_64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-x86_64-minimal-binonly.tar.xz) | 20.5 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-musl-x86_64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-x86_64-ultimate.tar.xz) | 86.3 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-musl-x86_64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-x86_64-ultimate-binonly.tar.xz) | 48.1 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-musl-x86_64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-x86_64-full.tar.xz) | 67.7 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-musl-x86_64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-x86_64-full-binonly.tar.xz) | 38.6 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-musl-x86_64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-x86_64-minimal.tar.xz) | 31.2 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-musl-x86_64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-x86_64-minimal-binonly.tar.xz) | 20.1 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-musl-x86_64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-x86_64-ultimate.tar.xz) | 86.3 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-musl-x86_64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-x86_64-ultimate-binonly.tar.xz) | 47.9 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-musl-x86_64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-x86_64-full.tar.xz) | 67.5 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-musl-x86_64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-x86_64-full-binonly.tar.xz) | 38.5 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-musl-x86_64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-x86_64-minimal.tar.xz) | 30.0 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-musl-x86_64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-x86_64-minimal-binonly.tar.xz) | 20.0 MiB |

</details>

</details>

<details>
<summary><b>Linux musl (aarch64)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-musl-aarch64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-aarch64-ultimate.tar.xz) | 79.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-aarch64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-aarch64-ultimate-binonly.tar.xz) | 43.7 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-musl-aarch64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-aarch64-full.tar.xz) | 61.2 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-aarch64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-aarch64-full-binonly.tar.xz) | 34.3 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-musl-aarch64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-aarch64-minimal.tar.xz) | 28.7 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-aarch64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-aarch64-minimal-binonly.tar.xz) | 18.4 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-musl-aarch64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-aarch64-ultimate.tar.xz) | 78.9 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-musl-aarch64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-aarch64-ultimate-binonly.tar.xz) | 43.2 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-musl-aarch64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-aarch64-full.tar.xz) | 60.3 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-musl-aarch64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-aarch64-full-binonly.tar.xz) | 33.8 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-musl-aarch64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-aarch64-minimal.tar.xz) | 27.9 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-musl-aarch64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-aarch64-minimal-binonly.tar.xz) | 17.9 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-musl-aarch64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-aarch64-ultimate.tar.xz) | 77.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-musl-aarch64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-aarch64-ultimate-binonly.tar.xz) | 42.7 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-musl-aarch64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-aarch64-full.tar.xz) | 59.6 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-musl-aarch64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-aarch64-full-binonly.tar.xz) | 33.4 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-musl-aarch64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-aarch64-minimal.tar.xz) | 27.5 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-musl-aarch64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-aarch64-minimal-binonly.tar.xz) | 17.6 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-musl-aarch64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-aarch64-ultimate.tar.xz) | 77.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-musl-aarch64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-aarch64-ultimate-binonly.tar.xz) | 42.6 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-musl-aarch64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-aarch64-full.tar.xz) | 59.2 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-musl-aarch64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-aarch64-full-binonly.tar.xz) | 33.3 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-musl-aarch64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-aarch64-minimal.tar.xz) | 26.4 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-musl-aarch64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-aarch64-minimal-binonly.tar.xz) | 17.5 MiB |

</details>

</details>

<details>
<summary><b>Linux musl (armv7)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-musl-armv7-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-armv7-ultimate.tar.xz) | 64.1 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-armv7-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-armv7-ultimate-binonly.tar.xz) | 35.9 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-musl-armv7-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-armv7-full.tar.xz) | 54.5 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-armv7-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-armv7-full-binonly.tar.xz) | 31.9 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-musl-armv7-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-armv7-minimal.tar.xz) | 26.4 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-armv7-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-armv7-minimal-binonly.tar.xz) | 17.3 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-musl-armv7-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-armv7-ultimate.tar.xz) | 63.3 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-musl-armv7-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-armv7-ultimate-binonly.tar.xz) | 35.5 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-musl-armv7-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-armv7-full.tar.xz) | 54.0 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-musl-armv7-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-armv7-full-binonly.tar.xz) | 31.4 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-musl-armv7-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-armv7-minimal.tar.xz) | 25.9 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-musl-armv7-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-armv7-minimal-binonly.tar.xz) | 16.9 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-musl-armv7-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-armv7-ultimate.tar.xz) | 63.4 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-musl-armv7-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-armv7-ultimate-binonly.tar.xz) | 35.0 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-musl-armv7-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-armv7-full.tar.xz) | 54.0 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-musl-armv7-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-armv7-full-binonly.tar.xz) | 31.0 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-musl-armv7-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-armv7-minimal.tar.xz) | 25.6 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-musl-armv7-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-armv7-minimal-binonly.tar.xz) | 16.5 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-musl-armv7-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-armv7-ultimate.tar.xz) | 62.4 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-musl-armv7-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-armv7-ultimate-binonly.tar.xz) | 34.9 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-musl-armv7-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-armv7-full.tar.xz) | 53.0 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-musl-armv7-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-armv7-full-binonly.tar.xz) | 30.9 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-musl-armv7-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-armv7-minimal.tar.xz) | 24.5 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-musl-armv7-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-armv7-minimal-binonly.tar.xz) | 16.4 MiB |

</details>

</details>

<details>
<summary><b>Linux musl (riscv64)</b></summary>

<details>
<summary>master (每日滚动快照)</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-master-20261219-0fe27170-musl-riscv64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-riscv64-ultimate.tar.xz) | 78.2 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-riscv64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-riscv64-ultimate-binonly.tar.xz) | 36.2 MiB |
| 标准 full(完整包) | [ffmpeg-master-20261219-0fe27170-musl-riscv64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-riscv64-full.tar.xz) | 64.2 MiB |
| 标准 full(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-riscv64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-riscv64-full-binonly.tar.xz) | 31.3 MiB |
| 精简 minimal(完整包) | [ffmpeg-master-20261219-0fe27170-musl-riscv64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-riscv64-minimal.tar.xz) | 33.5 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-master-20261219-0fe27170-musl-riscv64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/latest/ffmpeg-master-20261219-0fe27170-musl-riscv64-minimal-binonly.tar.xz) | 18.8 MiB |

</details>

<details>
<summary>9.1</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.1-musl-riscv64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-riscv64-ultimate.tar.xz) | 76.9 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.1-musl-riscv64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-riscv64-ultimate-binonly.tar.xz) | 35.6 MiB |
| 标准 full(完整包) | [ffmpeg-9.1-musl-riscv64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-riscv64-full.tar.xz) | 63.0 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.1-musl-riscv64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-riscv64-full-binonly.tar.xz) | 30.6 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.1-musl-riscv64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-riscv64-minimal.tar.xz) | 32.5 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.1-musl-riscv64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.1/ffmpeg-9.1-musl-riscv64-minimal-binonly.tar.xz) | 18.2 MiB |

</details>

<details>
<summary>9.0.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-9.0.2-musl-riscv64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-riscv64-ultimate.tar.xz) | 75.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-9.0.2-musl-riscv64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-riscv64-ultimate-binonly.tar.xz) | 35.1 MiB |
| 标准 full(完整包) | [ffmpeg-9.0.2-musl-riscv64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-riscv64-full.tar.xz) | 62.1 MiB |
| 标准 full(仅二进制) | [ffmpeg-9.0.2-musl-riscv64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-riscv64-full-binonly.tar.xz) | 30.2 MiB |
| 精简 minimal(完整包) | [ffmpeg-9.0.2-musl-riscv64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-riscv64-minimal.tar.xz) | 31.7 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-9.0.2-musl-riscv64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-9.0.2/ffmpeg-9.0.2-musl-riscv64-minimal-binonly.tar.xz) | 17.8 MiB |

</details>

<details>
<summary>8.1.2</summary>

| 变体 | 文件 | 大小 |
|:--|:--|--:|
| 全功能 ultimate(完整包) | [ffmpeg-8.1.2-musl-riscv64-ultimate.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-riscv64-ultimate.tar.xz) | 75.6 MiB |
| 全功能 ultimate(仅二进制) | [ffmpeg-8.1.2-musl-riscv64-ultimate-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-riscv64-ultimate-binonly.tar.xz) | 35.0 MiB |
| 标准 full(完整包) | [ffmpeg-8.1.2-musl-riscv64-full.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-riscv64-full.tar.xz) | 61.9 MiB |
| 标准 full(仅二进制) | [ffmpeg-8.1.2-musl-riscv64-full-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-riscv64-full-binonly.tar.xz) | 30.0 MiB |
| 精简 minimal(完整包) | [ffmpeg-8.1.2-musl-riscv64-minimal.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-riscv64-minimal.tar.xz) | 31.0 MiB |
| 精简 minimal(仅二进制) | [ffmpeg-8.1.2-musl-riscv64-minimal-binonly.tar.xz](https://github.com/buildpromax/ffmpeg/releases/download/ffmpeg-8.1.2/ffmpeg-8.1.2-musl-riscv64-minimal-binonly.tar.xz) | 17.7 MiB |

</details>

</details>

## 包内容说明

| 包类型 | 内容 |
|:--|:--|
| 完整包(默认) | `bin/` 可执行文件 + 库(Android: 静态 `.a` 与动态 `.so`; musl: 全静态 `.a`) + `include/` 头文件 + `BUILD_INFO.txt` |
| `-binonly` 仅二进制 | 仅 `ffmpeg` / `ffprobe` 可执行文件与 `BUILD_INFO.txt`, 无任何库/头文件, 适合纯命令行使用 |

> 两种平台的 `bin/ffmpeg` 均为**静态链接单文件**: musl 全静态; Android 静态链接(仅依赖系统 libc), 不需要随包携带 .so。

## 压缩格式说明

- **Linux musl**: `.tar.xz` — 压缩率最高, tar 保留可执行权限位, Linux 生态惯例 (Alpine/Termux/OpenWrt 原生支持)
- **Android**: `.zip` — Windows 资源管理器与手机文件管理器原生支持, 免安装第三方工具 (与 BtbN 的 win64 zip 同理)

## 构建变体

- `minimal` — 纯 FFmpeg, 无外部库
- `full` — 核心外部库: openssl, x264, x265, vpx, aom, dav1d, opus, mp3lame, vorbis, webp, freetype, fribidi, harfbuzz, libass, soxr, libxml2
- `ultimate` — 在 full 基础上尽量对齐 Termux 全功能构建: lcms2, opencore-amr, vo-amrwbenc, theora, fontconfig, libssh, libsrt, libbluray, dvdread/dvdnav, vidstab, vmaf, zimg, mysofa, openmpt, gme, svt-av1, xvid, zmq, rubberband, libjxl 等; Android 端额外启用 mediacodec / jni / vulkan (best-effort, 失败自动剔除不影响整体)

## 工作流

| 文件 | 触发 | 说明 |
|:--|:--|:--|
| `ffmpeg-auto.yml` | 每天 02:00 (UTC+8) | 自动编译最新 release (固定 tag `ffmpeg-<版本>`) + master 快照 (滚动 tag `latest`) |
| `ffmpeg-manual.yml` | 手动 | 固定版本 / 指定 NDK / 指定架构 任意组合, 可选是否发布 Release |

## 校验

各 Release 附带 `SHA256SUMS.txt`, 校验示例: `sha256sum -c SHA256SUMS.txt`
