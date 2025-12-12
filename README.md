# 3D Particle Gesture Control System | 3D粒子手势控制系统

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-r128-black?style=flat-square&logo=three.js" alt="Three.js">
  <img src="https://img.shields.io/badge/MediaPipe-Hands-green?style=flat-square" alt="MediaPipe">
  <img src="https://img.shields.io/badge/WebGL-Enabled-red?style=flat-square" alt="WebGL">
</p>

## 🎮 Live Demo | 在线演示

**[👉 Click here to try the demo | 点击这里体验演示](https://mrfeixiang.github.io/pu-threejs-love/)**

---

## 🇬🇧 English

### Overview

An interactive 3D particle system built with Three.js that responds to hand gestures captured via webcam using MediaPipe. Control particle animations with your hands and watch them dance to music!

### Features

#### 🖐️ Gesture Control
- **Scale Control**: Move hands apart to expand particles, bring them together to shrink
- **Rotation Speed**: Hands close together = fast rotation, hands apart = slow rotation
- **Color Response**: Hands close = warm red, hands apart = cool blue

#### ✨ 6 Particle Shapes
| Shape | Icon | Description |
|-------|------|-------------|
| Heart | ❤️ | Classic love heart shape |
| Flower | 🌸 | 6-petal flower pattern |
| Star | ⭐ | 5-pointed star |
| Christmas Tree | 🎄 | Conical tree shape |
| Firework | 🎆 | Exploding spherical burst |
| Spiral | 🌀 | Helical spiral pattern |

#### 🎛️ UI Control Panel
- Shape selection buttons
- Color picker for particle base color
- Particle count slider (1,000 - 10,000)
- Particle size slider

#### 🎵 Audio Visualization
- Upload any music file (MP3, WAV, etc.)
- Particles pulse and dance to the beat
- Real-time audio frequency analysis

#### 📊 Status Display
- Gesture detection status
- Hand distance measurement
- Scale ratio indicator
- Rotation speed indicator
- Audio response level

### How to Use

1. Open the demo link in a modern browser (Chrome recommended)
2. Allow camera permission when prompted
3. Place both hands in front of the camera
4. Move hands apart/together to control particles
5. Use the control panel to change shapes and colors
6. Upload music for audio-reactive particles

### Technical Stack

- **Three.js** - 3D rendering and particle system
- **MediaPipe Hands** - Real-time hand tracking
- **Web Audio API** - Audio analysis and visualization
- **WebGL Shaders** - Custom particle rendering

---

## 🇨🇳 中文

### 概述

这是一个使用 Three.js 构建的交互式 3D 粒子系统，通过 MediaPipe 捕获摄像头中的手势来控制粒子动画。用双手控制粒子，还能让它们随音乐起舞！

### 功能特性

#### 🖐️ 手势控制
- **缩放控制**：双手拉开放大粒子，靠近缩小粒子
- **旋转速度**：双手靠近 = 快速旋转，双手拉开 = 慢速旋转
- **颜色响应**：双手靠近 = 暖红色，双手拉开 = 冷蓝色

#### ✨ 6种粒子形状
| 形状 | 图标 | 描述 |
|------|------|------|
| 爱心 | ❤️ | 经典心形 |
| 花朵 | 🌸 | 6瓣花朵图案 |
| 星星 | ⭐ | 五角星形状 |
| 圣诞树 | 🎄 | 锥形树状 |
| 烟花 | 🎆 | 球形爆炸效果 |
| 螺旋 | 🌀 | 螺旋上升图案 |

#### 🎛️ UI控制面板
- 形状选择按钮
- 粒子颜色选择器
- 粒子数量滑块（1,000 - 10,000）
- 粒子大小滑块

#### 🎵 音频可视化
- 支持上传任意音乐文件（MP3、WAV等）
- 粒子随节拍跳动
- 实时音频频率分析

#### 📊 状态显示
- 手势检测状态
- 双手距离测量
- 缩放比例指示
- 旋转速度指示
- 音频响应级别

### 使用方法

1. 在现代浏览器中打开演示链接（推荐使用 Chrome）
2. 允许摄像头权限
3. 将双手放在摄像头前
4. 移动双手来控制粒子（拉开/靠近）
5. 使用控制面板切换形状和颜色
6. 上传音乐让粒子随音乐跳动

### 本地运行

由于浏览器安全限制，需要通过本地服务器运行：

```bash
# 使用 Python
python -m http.server 8080

# 或使用 Node.js
npx serve

# 然后访问 http://localhost:8080
```

### 技术栈

- **Three.js** - 3D 渲染和粒子系统
- **MediaPipe Hands** - 实时手部追踪
- **Web Audio API** - 音频分析和可视化
- **WebGL Shaders** - 自定义粒子渲染

---

## 📸 Screenshots | 截图

```
+------------------+------------------+
|     ❤️ Heart     |    🌸 Flower     |
+------------------+------------------+
|     ⭐ Star      |    🎄 Tree       |
+------------------+------------------+
|   🎆 Firework    |    🌀 Spiral     |
+------------------+------------------+
```

## 🔧 Browser Support | 浏览器支持

| Browser | Support |
|---------|---------|
| Chrome | ✅ Full |
| Firefox | ✅ Full |
| Safari | ⚠️ Partial |
| Edge | ✅ Full |

## 📝 License | 许可证

MIT License

## 🙏 Credits | 致谢

- [Three.js](https://threejs.org/)
- [MediaPipe](https://mediapipe.dev/)
- [Google Hands Solution](https://google.github.io/mediapipe/solutions/hands.html)
