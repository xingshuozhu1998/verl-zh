# verl 中文文档

阅读地址：<https://xingshuozhu1998.github.io/verl-zh/>。主页：<https://xingshuozhu1998.github.io/>。

这是官方文档 2026-12-05 的 latest 快照中文译本，并非实时更新或官方中文站。保留正文结构、代码、数学公式、外部链接、图片引用及原有版权信息。翻译和部署使用了 AI 辅助。

使用 GitHub Pages 从 main 分支根目录发布；`.nojekyll` 保留以下划线开头的资源目录。页面可直接作为静态文件托管，无需运行 Python 后端。资源解析服务仅作用于 /verl-zh/，将已缓存的图片和公式资源映射到本站副本。

## 本地查看

在仓库的父目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，打开 `http://127.0.0.1:8000/verl-zh/`。按 Ctrl+C 停止。

## 发布适配

调整站内根路径、Read the Docs 菜单数据和资源解析路径；将 13 处可定位到 HTML 的旧式 .rst/.md 链接改为静态 HTML 地址。原始译文快照保留在本地翻译目录。

## 本次文档更新

对比 2026-10-06 和 2026-12-05 两次官方 latest 文档快照，按文档源文件内容统计。部分改动只涉及链接、配置示例或目录结构。

[Precision Debugger（msprobe 精度调试器）指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/precision_analysis/precision_debugger.html) 更新于 11 月 17 日，补充 NPU 环境准备、训练步和进程筛选、支持阶段及 L0 模型绑定说明。

### 新增（31 个文件）

- [使用 RL（强化学习）-Kernel 在 DeepSeek-V4 和 DeepSeek-V4.1 上实现采样与重算对数概率逐位一致](https://xingshuozhu1998.github.io/verl-zh/advance/rl_kernel_zero_mismatch.html)
- [使用 NIXL 同步分片权重](https://xingshuozhu1998.github.io/verl-zh/advance/sharded_nixl_weight_sync.html)
- [单机 vLLM（大模型推理引擎） 多预填充、多解码实例采样](https://xingshuozhu1998.github.io/verl-zh/advance/vllm_multi_pd.html)
- [Ascend 教程](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/README.html)
- [NPU（神经网络处理器）-CI 贡献指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/contribution_guide/ascend_ci_guide.html)
- [模型评估](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/model_dev/evaluation.html)
- [训练配置参数和指标](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/model_dev/parameter_and_metrics.html)
- [迁移模型至 NPU（神经网络处理器） 指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/model_dev/transfer_to_npu_guide.html)
- [昇腾性能分析指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/performance/ascend_performance_analysis_guide.html)
- [昇腾性能调优指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/performance/perf_tuning_on_ascend.html)
- [精度对齐指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/precision_analysis/precision_alignment.html)
- [NPU（神经网络处理器） 常见问题解答](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/faq/faq.html)
- [Ascend后端功能指南：](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/feature_support/ascend_backend_features.html)
- [Ascend NPU（神经网络处理器）高级特性指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/feature_support/npu_advance_features.html)
- [Ascend 图像指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/get_start/dockerfile_build_guidance.html)
- [Ascend 安装指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/get_start/install_guidance.html)
- [Ascend 安装指南（适用于 Ascend 950PR&950DT 产品）](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/get_start/install_guidance_950.html)
- [Ascend 快速入门指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/get_start/quick_start.html)
- [Ascend ReTool 最佳实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/examples/ascend_retool_best_practice.html)
- [Ascend SGLang（大模型推理与服务框架） 最佳实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/examples/ascend_sglang_best_practices.html)
- [Ascend vLLM（大模型推理引擎） 最佳实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/examples/ascend_vllm_best_practices.html)
- [DAPO 模型优化实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/examples/dapo_multi_model_optimization_practice.html)
- [NPU（神经网络处理器） Qwen3-32B GSPO 优化实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/examples/gspo_optimization_practice.html)
- [多节点任务启动指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/examples/multi-machine_task_startup_practice.html)
- [Qwen3.5 Megatron NPU（神经网络处理器） 使用指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/examples/qwen3_5_megatron_npu.html)
- [NPU（神经网络处理器） 模型与算法支持](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/model_support/model_and_algorithm_support.html)
- [在 Blackwell 上以 MXFP4 对 MoE（混合专家模型） 模型进行量化感知训练](https://xingshuozhu1998.github.io/verl-zh/low_precision/mxfp4_qat.html)
- [在 Blackwell 上使用 MXFP8 进行强化学习训练](https://xingshuozhu1998.github.io/verl-zh/low_precision/mxfp8.html)
- [在 AMD ROCm（AMD GPU 计算软件平台） 上使用 MXFP8 进行强化学习训练](https://xingshuozhu1998.github.io/verl-zh/low_precision/mxfp8_rocm.html)
- [在 Blackwell 上使用 NVFP4 进行强化学习训练](https://xingshuozhu1998.github.io/verl-zh/low_precision/nvfp4.html)
- [低精度采样与量化感知训练](https://xingshuozhu1998.github.io/verl-zh/low_precision/qat.html)

### 修改（72 个文件）

- [使用 Checkpoint（检查点）支持容错训练](https://xingshuozhu1998.github.io/verl-zh/advance/checkpoint.html)
- [添加 DeepSeek V4（大语言模型）支持](https://xingshuozhu1998.github.io/verl-zh/advance/deepseek_v4_integration.html)
- [Delta Weight Sync（增量权重同步）](https://xingshuozhu1998.github.io/verl-zh/advance/delta_weight_sync.html)
- [用于可复现 RL（强化学习）训练的完全确定性](https://xingshuozhu1998.github.io/verl-zh/advance/determinism.html)
- [扩展到其他 RL（强化学习）(HF)（基于人类反馈的强化学习）算法](https://xingshuozhu1998.github.io/verl-zh/advance/dpo_extension.html)
- [动态资源调度](https://xingshuozhu1998.github.io/verl-zh/advance/dynamic_schedule.html)
- [使用 FSDP（完全分片数据并行）后端添加模型](https://xingshuozhu1998.github.io/verl-zh/advance/fsdp_extension.html)
- [FSDP（完全分片数据并行）-Turbo（高性能 FSDP 训练）后端](https://xingshuozhu1998.github.io/verl-zh/advance/fsdp_turbo_backend.html)
- [完全异步训练](https://xingshuozhu1998.github.io/verl-zh/advance/fully_async.html)
- [使用 Prometheus（指标采集系统）和 Grafana（监控可视化平台）监控 Rollout（策略采样生成）](https://xingshuozhu1998.github.io/verl-zh/advance/grafana_prometheus.html)
- [使用 Megatron-LM（大规模语言模型训练框架）后端添加模型](https://xingshuozhu1998.github.io/verl-zh/advance/megatron_extension.html)
- [一步训练](https://xingshuozhu1998.github.io/verl-zh/advance/one_step_off.html)
- [支持 LoRA（低秩适配）的 RL（强化学习）(HF)（基于人类反馈的强化学习）算法](https://xingshuozhu1998.github.io/verl-zh/advance/ppo_lora.html)
- [Reward Loop（奖励计算循环）](https://xingshuozhu1998.github.io/verl-zh/advance/reward_loop.html)
- [使用 RL（强化学习）-Insight（强化学习训练监控工具）监控训练](https://xingshuozhu1998.github.io/verl-zh/advance/rl_insight.html)
- [SkipManager：缓存和重放展开](https://xingshuozhu1998.github.io/verl-zh/advance/skip_manager.html)
- [V1 异步训练器](https://xingshuozhu1998.github.io/verl-zh/advance/v1_async_trainer.html)
- [On-Policy Distillation（同策略蒸馏，OPD）](https://xingshuozhu1998.github.io/verl-zh/algo/opd.html)
- [Rollout Correction（策略采样分布修正）](https://xingshuozhu1998.github.io/verl-zh/algo/rollout_corr.html)
- [AMD（处理器与 GPU（图形处理器） 厂商）ROCm（AMD GPU 计算软件平台）入门](https://xingshuozhu1998.github.io/verl-zh/amd_tutorial/amd_quick_start.html)
- [Trainer（训练器）接口](https://xingshuozhu1998.github.io/verl-zh/api/trainer.html)
- [工具函数](https://xingshuozhu1998.github.io/verl-zh/api/utils.html)
- [性能分析收集指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/performance/ascend_profiling.html)
- [verl（大模型强化学习训练框架） 中的 Precision Debugger（精度调试器，msprobe）](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/dev_guide/precision_analysis/precision_debugger.html)
- [Ascend（昇腾）（NPU（神经网络处理器））教程](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/en/index.html)
- [Ascend使用教程](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/README.html)
- [NPU-CI添加指导](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/contribution_guide/ascend_ci_guide.html)
- [模型评测](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/dev_guide/model_dev/evaluation.html)
- [训练配置参数与指标说明](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/dev_guide/model_dev/parameter_and_metrics.html)
- [模型迁移至NPU指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/dev_guide/model_dev/transfer_to_npu_guide.html)
- [昇腾性能分析指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/dev_guide/performance/ascend_performance_analysis_guide.html)
- [Profiling采集指导](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/dev_guide/performance/ascend_profiling.html)
- [昇腾性能调优指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/dev_guide/performance/perf_tuning_on_ascend.html)
- [精度对齐指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/dev_guide/precision_analysis/precision_alignment.html)
- [NPU 常见问题解答](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/faq/faq.html)
- [昇腾后端特性指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/feature_support/ascend_backend_features.html)
- [NPU高级特性指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/feature_support/npu_advance_features.html)
- [昇腾镜像说明](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/get_start/dockerfile_build_guidance.html)
- [昇腾安装指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/get_start/install_guidance.html)
- [昇腾安装指南(Ascend 950PR&950DT系列产品)](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/get_start/install_guidance_950.html)
- [昇腾快速上手说明](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/get_start/quick_start.html)
- [昇腾ReTool最佳实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/examples/ascend_retool_best_practice.html)
- [昇腾SGLang最佳实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/examples/ascend_sglang_best_practices.html)
- [昇腾vLLM最佳实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/examples/ascend_vllm_best_practices.html)
- [DAPO 模型优化实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/examples/dapo_multi_model_optimization_practice.html)
- [NPU Qwen3-32B GSPO 优化实践](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/examples/gspo_optimization_practice.html)
- [多机任务拉起操作指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/examples/multi-machine_task_startup_practice.html)
- [Qwen3.5 Megatron NPU 使用指南](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/examples/qwen3_5_megatron_npu.html)
- [NPU 模型与算法支持情况](https://xingshuozhu1998.github.io/verl-zh/ascend_tutorial/zh/model_support/model_and_algorithm_support.html)
- [TransferQueue（传输队列）数据系统](https://xingshuozhu1998.github.io/verl-zh/data/transfer_queue.html)
- [配置说明](https://xingshuozhu1998.github.io/verl-zh/examples/config.html)
- [PPO（近端策略优化） 代码架构](https://xingshuozhu1998.github.io/verl-zh/examples/ppo_code_architecture.html)
- [如何扩展 verl（大模型强化学习训练框架）](https://xingshuozhu1998.github.io/verl-zh/extend_guide.html)
- [多芯片支持](https://xingshuozhu1998.github.io/verl-zh/hardware/multi_chip_support.html)
- [HybridFlow（混合流）编程指南](https://xingshuozhu1998.github.io/verl-zh/hybrid_flow.html)
- [欢迎阅读 verl（大模型强化学习训练框架） 文档！](https://xingshuozhu1998.github.io/verl-zh/index.html)
- [verl（大模型强化学习训练框架） 中的 FP8（8 位浮点数）RL（强化学习）](https://xingshuozhu1998.github.io/verl-zh/low_precision/fp8.html)
- [Verl LLM（大语言模型）最佳实践（DAPO（解耦裁剪与动态采样策略优化）+ Qwen3-235B（通义千问模型））](https://xingshuozhu1998.github.io/verl-zh/perf/best_practices.html)
- [性能调优指南](https://xingshuozhu1998.github.io/verl-zh/perf/perf_tuning.html)
- [通过 Mooncake-Store 卸载 Rollout KV Cache](https://xingshuozhu1998.github.io/verl-zh/perf/rollout_kv_offload.html)
- [verl（大模型强化学习训练框架） 中的 PyTorch（深度学习框架） Profiling（性能剖析）](https://xingshuozhu1998.github.io/verl-zh/perf/torch_profiling.html)
- [准备后训练数据](https://xingshuozhu1998.github.io/verl-zh/preparation/prepare_data.html)
- [为数据集实现奖励函数](https://xingshuozhu1998.github.io/verl-zh/preparation/reward_function.html)
- [多轮 Rollout（轨迹采样）支持](https://xingshuozhu1998.github.io/verl-zh/sglang_multiturn/multiturn.html)
- [Sandbox Fusion（代码沙箱服务）工具集成](https://xingshuozhu1998.github.io/verl-zh/sglang_multiturn/sandbox_fusion.html)
- [搜索工具集成](https://xingshuozhu1998.github.io/verl-zh/sglang_multiturn/search_tool_example.html)
- [verl.single_controller的设计](https://xingshuozhu1998.github.io/verl-zh/single_controller.html)
- [安装](https://xingshuozhu1998.github.io/verl-zh/start/install.html)
- [Engine Workers（引擎工作进程）](https://xingshuozhu1998.github.io/verl-zh/workers/engine_workers.html)
- [PPO（近端策略优化） 训练器](https://xingshuozhu1998.github.io/verl-zh/workers/ray_trainer.html)
- [TorchTitan（PyTorch（深度学习框架） 原生大模型训练框架）后端](https://xingshuozhu1998.github.io/verl-zh/workers/torchtitan_workers.html)
- [TensorRT-LLM（大模型推理优化框架） 后端](https://xingshuozhu1998.github.io/verl-zh/workers/trtllm_worker.html)

### 移除（1 个文件）

- 原路径 `low_precision/nvfp4_qat.html`，相关内容见 [Blackwell 上的 NVFP4 强化学习](https://xingshuozhu1998.github.io/verl-zh/low_precision/nvfp4.html)。

## 阅读说明

本次更新沿用上游代码、公式及链接。Ray 调试教程的 3 张外链图片在抓取时返回 404。第三方在线服务需联网使用。
