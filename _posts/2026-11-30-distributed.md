---
layout: post
title:  "Compendium: Distributed Training"
---

Different kinds of parallelisms, comms strategies etc.

**Data Parallelism**

* [2024] [SimpleFSDP](https://arxiv.org/abs/2411.00284)  
* [2023] [PyTorch FSDP](https://arxiv.org/abs/2304.11277)  
* [2023] [ZeRO++](https://arxiv.org/abs/2306.10209)  
* [2021] [ZeRO-Infinity](https://arxiv.org/abs/2104.07857)  
* [2021] [ZeRO-Offload](https://arxiv.org/abs/2101.06840)  
* [2020] [PyTorch Distributed](https://arxiv.org/abs/2006.15704)  
* [2020] [Automatic Cross-Replica Sharding of Weight Update in DP](https://arxiv.org/abs/2004.13336)  
* [2019] [ZeRO](https://arxiv.org/abs/1910.02054)  
* [2012] [Large Scale Distributed Deep Networks](https://www.cs.toronto.edu/~ranzato/publications/DistBeliefNIPS2012_withAppendix.pdf)  
* [1986] [Distributed asynchronous deterministic SGD](https://web.mit.edu/dimitrib/www/DistAD.pdf)  


**Tensor/Model Parallelism**

* [2026] [Scalable Training of Mixture-of-Experts Models with Megatron Core](https://arxiv.org/abs/2603.07685)  
* [2024] [MegaScale: Scaling Large Language Model Training to More Than 10,000 GPUs](https://arxiv.org/abs/2402.15627)  
* [2024] [Async Tensor Parallelism in PyTorch](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487)  
* [2024] [Demystifying Tensor Parallelism](https://robotchinwag.com/posts/demystifying-tensor-parallelism/)  
* [2022] [Alpa: Automating Inter- and Intra-Operator Parallelism for Distributed Deep Learning](https://arxiv.org/abs/2201.12023)  
* [2022] [Reducing Activation Recomputation in Large Transformer Models](https://arxiv.org/abs/2205.05198)  
* [2021] [Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM](https://arxiv.org/abs/2104.04473)  
* [2021] [Amazon SageMaker Model Parallelism](https://arxiv.org/abs/2111.05972)  
* [2021] [Breaking the Computation and Communication Abstraction Barrier](https://arxiv.org/abs/2105.05720)  
* [2019] [Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism](https://arxiv.org/abs/1909.08053)  
* [2018] [Mesh-TensorFlow: Deep Learning for Supercomputers](https://arxiv.org/abs/1811.02084)  
* [2014] [One weird trick for parallelizing convolutional neural networks](https://arxiv.org/abs/1404.5997)  
* [2013] [Deep learning with COTS HPC systems](https://proceedings.mlr.press/v28/coates13.pdf)  
* [2012] [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)   


**Pipeline Parallelism**

* [2025] [DualPipeV](https://hackmd.io/@ufotalent/r1lVXsa9Jg)  
* [2024] [DualPipe](https://arxiv.org/abs/2412.19437)  
* [2023] [Zero Bubble Pipeline Parallelism](https://arxiv.org/abs/2401.10241)  
* [2022] [Breadth-First Pipeline Parallelism](https://arxiv.org/abs/2211.05953)  
* [2022] [Eager 1F1B](https://arxiv.org/abs/2211.05322)  
* [2021] [TeraPipe: Token-Level Pipeline Parallelism](https://arxiv.org/abs/2102.07988)  
* [2021] [Chimera: Efficiently Training Large-Scale Neural Networks with Bidirectional Pipelines](https://arxiv.org/abs/2107.06925)  
* [2020] [Memory-Efficient Pipeline-Parallel DNN Training](https://arxiv.org/abs/2006.09503)  
* [2018] [GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism](https://arxiv.org/abs/1811.06965)  
* [2018] [PipeDream: Fast and Efficient Pipeline Parallel DNN Training](https://arxiv.org/abs/1806.03377)  


**Context Parallelism**

* [2025] [Arctic Long Sequence Training](https://arxiv.org/abs/2506.13996)  
* [2024] [Context Parallelism for Scalable Million-Token Inference](https://arxiv.org/abs/2411.01783)  
* [2023] [Striped Attention: Faster Ring Attention for Causal Transformers](https://arxiv.org/abs/2311.09431)  
* [2023] [Ring Attention with Blockwise Transformers for Near-Infinite Context](https://arxiv.org/abs/2310.01889)  
* [2023] [DeepSpeed Ulysses: Enabling Training of Extreme Long Sequence Transformer Models](https://arxiv.org/abs/2309.14509)  
* [2021] [Sequence Parallelism: Long Sequence Training from System Perspective](https://arxiv.org/abs/2105.13120)  


**Expert Parallelism**

* [2026] [Supercharging Olmo-core for Efficient and Scalable MoE Training](https://arxiv.org/abs/2611.18956)  
* [2026] [Piper](https://arxiv.org/abs/2605.05049)  
* [2025] [MPipeMoE](https://arxiv.org/abs/2506.22175)  
* [2025] [MoE Parallel Folding](https://arxiv.org/abs/2504.14960)  
* [2025] [MegaScale-MoE](https://arxiv.org/abs/2505.11432)  
* [2023] [DeepSpeed-TED](https://arxiv.org/abs/2303.06318)  
* [2022] [DeepSpeed-MoE](https://arxiv.org/abs/2201.05596)  
* [2022] [MegaBlocks: Efficient Sparse Training with Mixture-of-Experts](https://arxiv.org/abs/2211.15841)  
* [2022] [Tutel: Adaptive Mixture-of-Experts at Scale](https://arxiv.org/abs/2206.03382)  
* [2022] [HetuMoE](https://arxiv.org/abs/2203.14685)  
* [2022] [MoESys](https://arxiv.org/abs/2205.10034)  
* [2021] [FastMoE: A Fast Mixture-of-Expert Training System](https://arxiv.org/abs/2103.13262)  


**Other**

* [2026] [How Thousands of GPUs Train One AI](https://www.youtube.com/watch?v=SlNxNpaNPdA)  
* [2026] [The Ultra-Scale Playbook Course](https://www.youtube.com/playlist?list=PLph-kuztJdw1kuU9wGhPFJZLQ23SQ18X8)  
* [2026] [Building a distributed training framework from first principles](https://www.youtube.com/watch?v=XoGvCBRnwLs)  
* [2026] [Training LLMs at Scale · Distributed Training](https://www.youtube.com/playlist?list=PLeEu3LmoCiwM)  
* [2025] [The Parallelism Mesh Zoo](https://blog.ezyang.com/2025/08/the-parallelism-mesh-zoo/)  
* [2024] [MAST: Global Scheduling of ML Training across Geo-Distributed Datacenters](https://www.usenix.org/conference/osdi24/presentation/choudhury)  
* [2024] [Jax Scaling Book](https://jax-ml.github.io/scaling-book/)  
* [2023] [Training LLMs at Scale - Stanford MLSys](https://www.youtube.com/watch?v=JA1l96tjrs4)  
* [2022] [Pathways: Asynchronous Distributed Dataflow for ML](https://arxiv.org/abs/2203.12533)  
* [2021] [How to Train Really Large Models on Many GPUs?](https://lilianweng.github.io/posts/2021-09-25-train-large/)  
* [2017] [Bringing HPC techniques to deep learning](https://www.cse.iitd.ac.in/~rijurekha/col730_2022/baidu_allreduce_oct6.pdf)  
* [2016] [An Introduction to Distributed Deep Learning](https://sebarnold.net/dist_blog/)  
* [2011] [HOGWILD!: A Lock-Free Approach to Parallelizing Stochastic Gradient Descent](https://arxiv.org/abs/1106.5730)  