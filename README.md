# water.cpp

用 C++17 逐帧渲染水面。选择 silver 银色反光、shoal 浅水焦散或 amber 暖色倒影。输出是连续的 PPM 图像。波面由高度场描述，不模拟翻卷的浪头。

Linux 下需要 g++、OpenMP、FFTW3 单精度开发库和 FFmpeg。

```sh
g++ -O3 -std=c++17 -fopenmp water.cpp -lfftw3f -o water
./water --check
./water silver 640 360 30 0 90 1 | ffmpeg -v error -f image2pipe -framerate 30 -vcodec ppm -i - -c:v libx264 -pix_fmt yuv420p silver.mp4
```

参数依次为场景、宽、高、帧率、起始帧、帧数、每帧快门采样数。提高采样数可减轻运动中的闪烁。

源自 [motion-skills](https://github.com/LIghtJUNction/motion-skills/tree/24ed0df/skills/scientific-macro-cinema)。本仓库单独以 MIT 许可分发 water.cpp 源码。FFTW 等依赖遵循各自的许可。《风经过的地方》对波场和反射做了适配，本仓库只包含独立水面渲染器。
