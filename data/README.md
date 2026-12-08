# Data

The FORTH-TRACE dataset is included in this repository.

```
data/
└── dataset/
    ├── part0/
    ├── part1/
    ├── ...
    └── part14/
```

Each participant has one headerless CSV per device (`part<N>dev<M>.csv`, 12 columns: device id, 9 sensor values, timestamp, label). The notebooks use the right wrist (device 2) and left ankle (device 5).

If your folder has a different name, change `DATA_DIR` in the first code cell of each notebook.

**Citation:** K. Karagiannaki, A. Panousopoulou, P. Tsakalides, *A Benchmark Study on Feature Selection for Human Activity Recognition*, UbiComp 2016.
