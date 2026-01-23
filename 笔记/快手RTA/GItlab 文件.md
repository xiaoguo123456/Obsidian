# 项目执行流程

## 入口文件

http://gitlab.weimiaocaishang.com/cq-algorithm/dl_engine/-/blob/main/kwai_rta_recall_loss_v1.sh

---


## 详细步骤

| 步骤  | 文件路径                                | 功能描述            |
| :-: | ----------------------------------- | --------------- |
|  1  | `kwai_rta_recall_loss_v1.sh`        | 入口脚本            |
|  2  | `tasks/main.py`                     | 解析参数 → 初始化分布式配置 |
|  3  | `tasks/model_builder.py`            | 创建 ModelEngine  |
|  4  | `data_preprocess/data_inputs.py`    | 加载数据            |
|  5  | `feature_conf/kwai_rta_feats.py`    | 特征配置            |
|  6  | `models/kwai_rta_recall_loss_v2.py` | 模型前向传播 + 损失计算   |
|  7  | 循环执行                                | 训练/评估循环         |

---

## 核心文件结构

### 1. kwai_rta_recall_loss_v1.sh (启动脚本)

- 定义训练数据路径、评估数据路径
- 调用 tasks/main.py 并传递超参数（batch_size、学习率、损失函数权重等）

### 2. tasks/main.py (主入口)

- 解析命令行参数
- 初始化分布式训练配置
- 创建 ModelEngine 并执行训练/评估/预测任务

### 3. tasks/model_builder.py (模型引擎)

- ModelEngine 类：核心训练引擎
- build_estimator(): 构建 TensorFlow Estimator
- train_and_evaluate(): 训练和评估的主流程
- export(): 导出模型为 SavedModel 格式

### 4. models/kwai_rta_recall_loss_v2.py (模型定义)

- model_fn(): 模型主函数
- recall_aware_loss(): 自定义召回感知损失函数
- din_tensor(): DIN (Deep Interest Network) 风格的特征交互
- 混合损失：BCE + Recall-aware loss (通过 bce 参数控制权重)

### 5. feature_conf/kwai_rta_feats.py (特征配置)

- src_feat_schema: 定义特征 schema (age, city_code, device_tag, device_type, label)
- input_field_schema: 将特征分组为 user_fields 和 context_fields
- FeatConf: 封装特征配置的对象

### 6. data_preprocess/data_inputs.py (数据输入)

- input_fn_builder(): 构建 TFRecord 数据集的输入函数
- parser(): 解析 TFRecord 数据
- 支持训练/评估/预测三种模式的数据加载

### 7. conf/flags.py (命令行参数)

- 定义所有超参数：学习率、batch_size、正则化系数、衰减率等
- 定义路径参数：数据路径、模型保存路径

### 8. common/utils.py (工具函数)

- load_application_instance(): 动态加载模块/类/函数
- get_file_from_dir(): 根据日期范围获取数据文件
- build_tf_feat_schema(): 构建 TensorFlow 特征 schema
- construct_feat_columns(): 构建 feature columns

### 9. models/helper/common_func.py (模型辅助函数)

- get_tensor_from_conf(): 从特征配置提取 tensor
- dense_layer(): 创建全连接层
- din_tensor(): DIN 特征交互实现

### 10. conf/config.py (配置类)

- AutoSetKV: 简单的配置对象类，用于动态设置属性
