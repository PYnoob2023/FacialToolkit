# FacialToolkit · 面部分析与人脸工具箱

基于 Python、Tkinter（ttkbootstrap）及多种计算机视觉库构建的桌面小工具集合，整合了面部分析、五官比例娱乐评分和双人脸相似度对比三个独立模块。

A desktop facial analysis toolkit built with Python and Tkinter (`ttkbootstrap`), bundling three standalone GUI modules: facial attribute analysis, landmark-based geometric scoring, and face similarity comparison.

---

## 模块说明 / Modules

| 脚本 / Script | 核心依赖 / Core Library | 功能说明 / Description |
|---|---|---|
| `图形化.py` | `ttkbootstrap`, `psutil` | 主启动面板，用于启动以下三个子模块 / Launcher GUI |
| `面部分析.py` | `deepface`, `opencv-python` | 基于 DeepFace 识别年龄、性别、情绪、人种，附带 BMI 计算 / Facial attribute analysis + BMI calculator |
| `颜值打分.py` | `dlib`, `opencv-python` | 基于 dlib 68 点人脸关键点计算五官几何比例（娱乐实验向）/ Landmark geometric scoring demo |
| `相似度对比.py` | `face_recognition`, `opencv-python` | 对比两张照片的人脸特征向量距离并给出相似度分数 / Two-image face similarity score |

---

## 安装与运行 / Quick Start

```bash
git clone https://github.com/PYnoob2023/FacialToolkit.git
cd FacialToolkit
pip install -r requirements.txt
```

> **前置模型文件 / Required Model (`颜值打分.py`)**：
> 运行 `颜值打分.py` 需要将 dlib 官方 68 点人脸特征点模型 `shape_predictor_68_face_landmarks.dat` 放置在仓库根目录（可从 dlib 官方模型库下载 `shape_predictor_68_face_landmarks.dat.bz2` 并解压）。
>
> **安装提示**：`dlib` 与 `face_recognition` 在 Windows 上通常需要 CMake / C++ 编译环境或对应 Python 版本的预编译 wheel。

启动主界面 / Launch GUI:

```bash
python 图形化.py
```

也可直接单独运行任意子脚本（例如 `python 面部分析.py`）。

## License

MIT License — see [LICENSE](LICENSE).
