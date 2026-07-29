# `🍎`EVE: Todo en Video puede ser Segmentado End-to-End.

**🍎EVE** (**E**verything in **V**ideo can be Segmented **E**nd-to-End) es una herramienta sencilla destinada a la segmentación automática o interactiva de cualquier elemento en videos. Incorpora algoritmos que incluyen [SAM (Segment Anything)](https://github.com/facebookresearch/segment-anything) y [XMem (Long-Term Video Object Segmentation with an Atkinson-Shiffrin Memory Model)](https://github.com/hkchengrex/XMem). El SAM nativo se utiliza para codificar y decodificar información de imagen y producir predicciones de fotogramas individuales, mientras que XMem dota a EVE de la capacidad de integrar información temporal. 🍎EVE puede entrenarse de extremo a extremo (end-to-end), lo que permite a los usuarios ajustarlo fácilmente con sus propios conjuntos de datos.

## 🚀Actualizaciones

* [2023/05/18] ¡Lanzamos 🍎EVE!

## 😄Requisitos

```shell
conda create -n EVE python=3.8 -y
conda activate EVE

# video_demo
pip install gradio

# XMem
conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia
pip install opencv-python
pip install -r requirements.txt

# SAM
# El SAM que utilizamos está modificado, 
# no ejecute 'pip install git+https://github.com/facebookresearch/segment-anything.git'
pip install pycocotools matplotlib onnxruntime onnx

# davis2017evaluation
cd davis2017evaluation
python setup.py install

```

## 🎏Primeros Pasos

### Tutoriales en Video

1. Segmentar todo en el video.

   ![EVE_demo_0.mp4](docs/docs_EVE/EVE_demo_0.gif)
2. Segmentar un objeto específico en el video.

   ![EVE_demo_1.mp4](docs/docs_EVE/EVE_demo_1.gif)

### Tutoriales Detallados

Por favor, consulte [TOTARIALS.md](docs/TUTORIALS.md) para más detalles.

## ⛵️Experimentos en VOS

### Conjuntos de Datos

Si desea reentrenar 🍎EVE en conjuntos de datos de VOS (por ejemplo, DAVIS2017 o YouTubeVOS2019), debe estructurar los conjuntos de datos (DV17, YV18, YV19) de la siguiente manera:

```
DATASETS
├── DAVIS2017
│   ├── Annotations
│   │   └── 480p [150 entries]
│   ├── ImageSets
│   │   ├── 2016
│   │   │   ├── train.txt
│   │   │   └── val.txt
│   │   └── 2017
│   │       ├── test-challenge.txt
│   │       ├── test-dev.txt
│   │       ├── train.txt
│   │       └── val.txt
│   └── JPEGImages
|       └── 480p [150 entries]
└── YoutubeVOS2019
    ├── test
    │   ├── Annotations [541 entries]
    │   ├── JPEGImages [541 entries]
    │   └── meta.json
    ├── train
    │   ├── Annotations [3471 entries]
    │   ├── JPEGImages [3471 entries]
    │   └── meta.json
    └── valid
        ├── Annotations [507 entries]
        ├── JPEGImages [507 entries]
        └── meta.json

```

### Reentrenamiento en VOS

Por favor, consulte [train_s2.sh](sam_scripts/train_s2.sh) para más detalles.

### Inferencia en VOS

```

python sam_scripts/eval_EVE.py \
--eval_on_dv17 \
--model_type vit_h \
--output output/D17_val_EVE \
--model saves/EVE.pth

```

Rendimiento en DAVIS2017-val

| J&F-Mean |   J-Mean | J-Recall | J-Decay | F-Mean | F-Recall | F-Decay |
| :------- | -------: | :------: | :------: | :-----: | :------: | :------: |
| 0.831953 | 0.805476 | 0.893966 | 0.071745 | 0.85843 | 0.929103 | 0.098502 |

## 🔧Lista de Pendientes (TODO)

* [ ] Habilitar que 🍎EVE pueda eliminar objetos.
* [ ] Desarrollar una función para utilizar máscaras interactivas o trazos para guiar a 🍎EVE.
* [ ] Habilitar que 🍎EVE refine las máscaras en el proceso intermedio de inferencia.
* [ ] Crear una demo interactiva local.
* [ ] Entrenar 🍎EVE mediante el motor de datos propuesto por [SAM](https://github.com/facebookresearch/segment-anything).

## 👏 Agradecimientos

Este proyecto se basa en [XMem](https://github.com/hkchengrex/XMem) y [Segment-Anything](https://github.com/facebookresearch/segment-anything). El diseño de `demo_video` está inspirado en [SAM-Track](https://github.com/z-x-yang/Segment-and-Track-Anything). Gracias por su excepcional trabajo.
