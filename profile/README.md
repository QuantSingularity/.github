<p align="center">
  <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/header.jpg" alt="QuantSingularity" width="100%">
</p>

<p align="center">
  <a href="https://quantsingularity.github.io/Ledger/"><img src="https://img.shields.io/badge/Website-Live-0a1f6e?style=for-the-badge" alt="Website"></a>
  <a href="https://www.linkedin.com/company/quantsingularity"><img src="https://img.shields.io/badge/LinkedIn-Follow-0a1f6e?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://github.com/orgs/QuantSingularity/repositories"><img src="https://img.shields.io/badge/Repositories-71-0a1f6e?style=for-the-badge&logo=github&logoColor=white" alt="71 repositories"></a>
</p>

QuantSingularity is an independent research and engineering lab working at the intersection of quantitative finance, artificial intelligence, blockchain, and multi-agent systems. We design and ship production-ready architectures that translate advanced research into reliable, auditable systems for real-world financial and regulatory environments.

> [!NOTE]
> **Mission.** To engineer rigorous and auditable intelligent systems for finance by integrating data-driven modeling, machine learning, reinforcement learning, and decentralized technologies, enabling effective risk management, automated operations, and decision-ready insights at institutional scale.

## What We Build

|                                                                           Area                                                                           | Focus                                                                                |
| :------------------------------------------------------------------------------------------------------------------------------------------------------: | ------------------------------------------------------------------------------------ |
|          <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-trading.svg" alt="Trading" width="200">          | Risk-aware quantitative trading systems and portfolio intelligence platforms         |
|             <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-defi.svg" alt="DeFi" width="200">             | Decentralized finance infrastructure, blockchain analytics, and security frameworks  |
|         <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-treasury.svg" alt="Treasury" width="200">         | Treasury, liquidity, and payment-control platforms with auditable approval workflows |
|           <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-agents.svg" alt="Agents" width="200">           | Multi-agent systems for automation, compliance, orchestration, and risk intelligence |
| <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-ml-and-contracts.svg" alt="ML and Contracts" width="200"> | Reproducible ML pipelines, production-grade backtests, and hardened smart contracts  |

## Engineering Principles

|                                                                       Principle                                                                        | In practice                                                              |
| :----------------------------------------------------------------------------------------------------------------------------------------------------: | ------------------------------------------------------------------------ |
|  <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-modular-design.svg" alt="Modular design" width="200">  | Clear separation of data, model, execution, and infrastructure layers    |
| <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-reproducibility.svg" alt="Reproducibility" width="200"> | Deterministic experiments, fixed seeds, and published artifacts          |
|    <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-auditability.svg" alt="Auditability" width="200">    | Explainability, evidence aggregation, and regulatory-grade logging       |
|     <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-performance.svg" alt="Performance" width="200">     | Measurable benchmarks across latency, backtest metrics, and CI pipelines |
|        <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/label-security.svg" alt="Security" width="200">        | Hardened smart contracts, dependency scanning, and continuous monitoring |

## Featured: Parallax

[**Parallax**](https://github.com/QuantSingularity/Parallax) records every money decision so that it can be replayed exactly, and re-run under new rules or a new model before they go live. It brings the other five platform services together.

```mermaid
flowchart LR
    datasync[DataSync<br/>market data] --> parallax{{Parallax<br/>decide, record, replay}}
    bridgex[BridgeX<br/>bank connections] --> parallax
    parallax <--> clarium[Clarium<br/>rules and audit chain]
    parallax <--> cortex[Cortex<br/>models and drift]
    parallax -.-> vantage[Vantage<br/>traces and metrics]

    classDef data fill:#0a1f6e,stroke:#8fa8ff,color:#ffffff
    classDef core fill:#ffffff,stroke:#0a1f6e,color:#0a1f6e,stroke-width:4px
    classDef check fill:#0a1f6e,stroke:#8fa8ff,color:#ffffff
    classDef model fill:#0a1f6e,stroke:#8fa8ff,color:#ffffff
    classDef watch fill:#061244,stroke:#8fa8ff,color:#ffffff,stroke-dasharray:4 3
    class datasync,bridgex data
    class parallax core
    class clarium check
    class cortex model
    class vantage watch
```

## Portfolio

Our portfolio spans 71 open-source repositories across seven major domains: fullstack financial applications, platform infrastructure and core services, multi-agent AI frameworks, deep learning research, research anthologies, quantitative libraries and engines, and quantitative methods notebooks. Every project includes a dedicated README with examples, documentation, and demo instructions.

<p align="center">
  <a href="#fullstack"><img src="https://img.shields.io/badge/Fullstack_Apps-24-0a1f6e?style=for-the-badge" alt="Fullstack Apps: 24"></a>
  <a href="#platform"><img src="https://img.shields.io/badge/Platform_Infra-6-0a1f6e?style=for-the-badge" alt="Platform Infra: 6"></a>
  <a href="#agents"><img src="https://img.shields.io/badge/Multi_Agent_AI-8-0a1f6e?style=for-the-badge" alt="Multi Agent AI: 8"></a>
  <a href="#deep-learning"><img src="https://img.shields.io/badge/Deep_Learning-6-0a1f6e?style=for-the-badge" alt="Deep Learning: 6"></a>
  <a href="#anthologies"><img src="https://img.shields.io/badge/Anthologies-2-0a1f6e?style=for-the-badge" alt="Anthologies: 2"></a>
  <a href="#libraries"><img src="https://img.shields.io/badge/Libraries_and_Engines-4-0a1f6e?style=for-the-badge" alt="Libraries and Engines: 4"></a>
  <a href="#notebooks"><img src="https://img.shields.io/badge/Notebooks-21-0a1f6e?style=for-the-badge" alt="Notebooks: 21"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/languages.svg" alt="Repositories by main language" width="100%">
</p>

<a name="fullstack"></a>

<img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/fullstack.svg" alt="Fullstack Financial Applications, 24 repositories" width="100%">

Production-ready platforms spanning trading, banking, DeFi, treasury, risk management, and blockchain infrastructure.

| Project                                                                | Description                                                                                                                                         |                                                           Language                                                            |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------: |
| **[AlphaMind](https://github.com/QuantSingularity/AlphaMind)**         | Institutional-grade quantitative AI trading system with alpha signal generation, execution engine, and live risk controls                           |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[QuantumAlpha](https://github.com/QuantSingularity/QuantumAlpha)**   | Advanced AI hedge fund platform integrating factor models, RL execution, and portfolio-level drawdown controls                                      |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[BlockScore](https://github.com/QuantSingularity/BlockScore)**       | Blockchain credit scoring and on-chain analytics platform with wallet behavior modeling and DeFi risk profiling                                     |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[BlockGuardian](https://github.com/QuantSingularity/BlockGuardian)** | Security and compliance monitoring platform with transaction anomaly detection and audit logging                                                    |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[CarbonXchange](https://github.com/QuantSingularity/CarbonXchange)** | Carbon credit trading and environmental finance platform with registry integration and offset verification                                          |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[QuantumWealth](https://github.com/QuantSingularity/QuantumWealth)** | AI-powered wealth management and robo-advisory platform with goal-based planning and tax-aware rebalancing                                          |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[QuantumNest](https://github.com/QuantSingularity/QuantumNest)**     | AI-powered tokenized asset investment platform with Solidity-based fractional ownership and a Next.js PWA                                           |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[QuantumVest](https://github.com/QuantSingularity/QuantumVest)**     | AI-powered predictive investment analytics platform with on-chain analytics and Solidity-based data tracking                                        |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[Optionix](https://github.com/QuantSingularity/Optionix)**           | Options pricing and derivatives analytics platform with Greeks/IV modeling and Solidity-based blockchain settlement                                 |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[ChainFinity](https://github.com/QuantSingularity/ChainFinity)**     | Cross-chain DeFi risk management platform with protocol exposure monitoring and collateral analytics                                                |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[Fluxion](https://github.com/QuantSingularity/Fluxion)**             | Synthetic asset liquidity engine with zero-knowledge proof pricing (Circom/Groth16) and Chainlink CCIP cross-chain routing                          |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[DeltaForge](https://github.com/QuantSingularity/DeltaForge)**       | Multi-strategy AI trading platform with live execution, risk management, machine learning, and backtesting                                          |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[QuantYield](https://github.com/QuantSingularity/QuantYield)**       | Yield optimization and fixed-income analytics platform with duration, convexity, and spread modeling                                                |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[AlphaFX](https://github.com/QuantSingularity/AlphaFX)**             | Foreign exchange quantitative trading and analysis platform with multi-currency signal generation and execution                                     |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[RiskOptimizer](https://github.com/QuantSingularity/RiskOptimizer)** | Portfolio risk optimization (VaR, CVaR, tracking error, factor exposure limits) with a Solidity blockchain ledger                                   |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[Flowlet](https://github.com/QuantSingularity/Flowlet)**             | Embedded finance platform with modular APIs for payments, ledgering, and financial product orchestration                                            |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[NexaFi](https://github.com/QuantSingularity/NexaFi)**               | Enterprise-grade AI-driven fintech platform with credit scoring, fraud detection, and regulatory reporting modules, plus a mobile-optimized web app |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[Quantis](https://github.com/QuantSingularity/Quantis)**             | Quantitative signal generation and backtesting framework with walk-forward validation and transaction cost modeling                                 |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[QuantLOB](https://github.com/QuantSingularity/QuantLOB)**           | High-performance limit order book implementation with nanosecond-level event processing and market impact analytics                                 |      <img src="https://img.shields.io/badge/C%2B%2B-0a1f6e?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">       |
| **[AlphaForge](https://github.com/QuantSingularity/AlphaForge)**       | Production-grade quantitative trading platform with portfolio management, risk analytics, execution, and event-driven backtesting                   |      <img src="https://img.shields.io/badge/C%2B%2B-0a1f6e?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">       |
| **[Ballast](https://github.com/QuantSingularity/Ballast)**             | Treasury and liquidity management platform with cash forecasting, FX hedging, risk analytics, and payment approval workflows                        |          <img src="https://img.shields.io/badge/C%23-0a1f6e?style=flat-square&logo=dotnet&logoColor=white" alt="C#">          |
| **[FinovaBank](https://github.com/QuantSingularity/FinovaBank)**       | Digital banking platform with core banking services, account management, and open banking API integration                                           |        <img src="https://img.shields.io/badge/Java-0a1f6e?style=flat-square&logo=openjdk&logoColor=white" alt="Java">         |
| **[LendSmart](https://github.com/QuantSingularity/LendSmart)**         | DeFi lending platform with Solidity smart contracts, ML credit scoring, and delinquency forecasting                                                 | <img src="https://img.shields.io/badge/JavaScript-0a1f6e?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript"> |
| **[FinFlow](https://github.com/QuantSingularity/FinFlow)**             | Financial workflow automation and orchestration platform with event-driven pipelines and approval routing                                           | <img src="https://img.shields.io/badge/TypeScript-0a1f6e?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> |

<a name="platform"></a>

<img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/platform.svg" alt="Platform Infrastructure &amp; Core Services, 6 repositories" width="100%">

Foundational tooling that powers data ingestion, ML operations, observability, compliance, open banking connectivity, and auditable payment decisions across the QuantSingularity ecosystem.

| Project                                                      | Description                                                                                                                                                              |                                                           Language                                                            |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------: |
| **[Parallax](https://github.com/QuantSingularity/Parallax)** | Decision and audit layer for payments with compliance screening, signed audit records, exact replay, what-if testing of new rules and models, and model drift protection |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[DataSync](https://github.com/QuantSingularity/DataSync)** | Market data layer for ingesting, normalizing, and distributing real-time and historical feeds across internal services                                                   |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[Cortex](https://github.com/QuantSingularity/Cortex)**     | MLOps backbone with a feature store, model registry, drift detection, and automated retraining scheduler                                                                 |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[Vantage](https://github.com/QuantSingularity/Vantage)**   | Observability stack with distributed tracing, metrics aggregation, alerting, and latency profiling for live systems                                                      |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[Clarium](https://github.com/QuantSingularity/Clarium)**   | RegTech compliance module with rule-based screening, audit logging, regulatory report generation, and policy enforcement                                                 |       <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">       |
| **[BridgeX](https://github.com/QuantSingularity/BridgeX)**   | Open banking connector with PSD2-compliant account data aggregation, consent management, and partner API adapters                                                        | <img src="https://img.shields.io/badge/TypeScript-0a1f6e?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> |

<a name="agents"></a>

<img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/agents.svg" alt="Multi-Agent AI Frameworks, 8 repositories" width="100%">

Intelligent multi-agent systems built for automation, AML, fraud detection, credit underwriting, and risk orchestration.

| Project                                                                                                                                                                    | Description                                                                                                    |                                                     Language                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------: |
| **[Multi-Agent-AI-Systems-for-Financial-Fraud-Detection](https://github.com/QuantSingularity/Multi-Agent-AI-Systems-for-Financial-Fraud-Detection)**                       | Collaborative agent networks for detecting financial fraud patterns                                            | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Explainable-AI-Agents-for-Transparent-Financial-Decision-Making](https://github.com/QuantSingularity/Explainable-AI-Agents-for-Transparent-Financial-Decision-Making)** | XAI-powered agents that provide auditable financial decisions                                                  | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Agentic-AI-for-AML-and-Regulatory-Compliance](https://github.com/QuantSingularity/Agentic-AI-for-Anti-Money-Laundering-and-Regulatory-Compliance)**                     | Autonomous agents for anti-money laundering and compliance workflows                                           | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[LLM-Powered-Multi-Agent-Frameworks-for-Algorithmic-Trading](https://github.com/QuantSingularity/LLM-Powered-Multi-Agent-Frameworks-for-Algorithmic-Trading)**           | Large language model driven multi-agent trading systems                                                        | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Multi-Agent-AI-for-Credit-Underwriting-and-Risk-Assessment](https://github.com/QuantSingularity/Multi-Agent-AI-for-Credit-Underwriting-and-Risk-Assessment)**           | Distributed agent systems for credit analysis and risk scoring                                                 | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[MARL-for-Portfolio-Optimization-and-Risk-Diversification](https://github.com/QuantSingularity/MARL-for-Portfolio-Optimization-and-Risk-Diversification)**               | Multi-agent reinforcement learning for portfolio construction                                                  | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[MARL-for-Enterprise-Grade-Cross-Chain-DeFi-Optimization](https://github.com/QuantSingularity/MARL-for-Enterprise-Grade-Cross-Chain-DeFi-Optimization)**                 | Multi-agent RL for cross-chain DeFi strategy optimization                                                      | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Agentic-AI-for-Quantitative-Research-and-Alpha-Discovery](https://github.com/QuantSingularity/Agentic-AI-for-Quantitative-Research-and-Alpha-Discovery)**               | Nine-agent AI framework automating quant research from hypothesis generation through leakage-aware backtesting | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |

<a name="deep-learning"></a>

<img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/deep-learning.svg" alt="Deep Learning Research, 6 repositories" width="100%">

Research projects exploring deep reinforcement learning, graph neural networks, quantum-enhanced methods, and neural architectures for financial applications.

| Project                                                                                                                                                                  | Description                                                                                                                   |                                                     Language                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------: |
| **[Deep-Learning-for-HFT-Market-Microstructure-Spoofing-Detection](https://github.com/QuantSingularity/Deep-Learning-for-HFT-Market-Microstructure-Spoofing-Detection)** | Deep learning models to detect spoofing and manipulation in high-frequency data                                               | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Explainable-Deep-Learning-for-Financial-Volatility-Forecasting](https://github.com/QuantSingularity/Explainable-Deep-Learning-for-Financial-Volatility-Forecasting)** | Interpretable neural architectures for volatility prediction                                                                  | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[DRL-Portfolio-Optimization-PPO-QR-DDPG-SAC](https://github.com/QuantSingularity/DRL-Portfolio-Optimization-PPO-QR-DDPG-DDPG-SAC)**                                    | Comparative deep reinforcement learning study with PPO, QR-DDPG, and SAC algorithms                                           | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Quantum-Enhanced-Deep-RL-for-CBDC-Optimization](https://github.com/QuantSingularity/Quantum-Enhanced-Deep-RL-for-CBDC-Optimization)**                                 | Quantum-enhanced deep reinforcement learning for central bank digital currency optimization                                   | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Graph-Enhanced-LSTM-for-Volatility-and-Contagion-Forecasting](https://github.com/QuantSingularity/Graph-Enhanced-LSTM-for-Volatility-and-Contagion-Forecasting)**     | Graph-enhanced LSTM with attention for joint volatility forecasting, Value-at-Risk estimation, and systemic contagion mapping | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **[Quantum-Graph-RL-for-CBDC-Systemic-Risk-Management](https://github.com/QuantSingularity/Quantum-Graph-RL-for-CBDC-Systemic-Risk-Management)**                         | Multi-agent quantum graph reinforcement learning for CBDC liquidity allocation and systemic risk management                   | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python"> |

<a name="anthologies"></a>

<img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/anthologies.svg" alt="Research Anthologies, 2 repositories" width="100%">

Multi-notebook research collections. Each notebook in these two repositories was later expanded into a standalone, production-grade repository listed under Multi-Agent AI Frameworks and Deep Learning Research above.

| Project                                                            | Description                                                                                                                                                                                                            |                                                           Language                                                            |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------: |
| **[QuantAgents](https://github.com/QuantSingularity/QuantAgents)** | Seven-notebook collection on multi-agent AI for quantitative finance, spanning fraud detection, explainable decisions, AML compliance, LLM-driven trading, credit underwriting, and multi-agent reinforcement learning | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[QuantPapers](https://github.com/QuantSingularity/QuantPapers)** | Six executable research papers on deep learning, reinforcement learning, graph neural networks, quantum finance, and explainable AI for quantitative finance                                                           | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |

<a name="libraries"></a>

<img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/libraries.svg" alt="Quantitative Libraries &amp; Engines, 4 repositories" width="100%">

Standalone computational libraries implementing core quantitative finance methods, built for correctness and performance rather than deployment as applications.

| Project                                                              | Description                                                                                                                            |                                                      Language                                                      |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------: |
| **[BTOS](https://github.com/QuantSingularity/BTOS)**                 | Event-driven backtesting engine and research OS with exchange simulation, portfolio/risk accounting, and Python bindings               | <img src="https://img.shields.io/badge/C%2B%2B-0a1f6e?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"> |
| **[AADXVA](https://github.com/QuantSingularity/AADXVA)**             | Header-only adjoint algorithmic differentiation engine for equity XVA (CVA/DVA/FVA/MVA), wrong-way risk, and forward SIMM-proxy margin | <img src="https://img.shields.io/badge/C%2B%2B-0a1f6e?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"> |
| **[radonlab](https://github.com/QuantSingularity/radonlab)**         | Monte Carlo Greeks for discontinuous payoffs via likelihood-ratio, smoothing, and conditional Monte Carlo estimators                   | <img src="https://img.shields.io/badge/Python-0a1f6e?style=flat-square&logo=python&logoColor=white" alt="Python">  |
| **[radonlab-cpp](https://github.com/QuantSingularity/radonlab-cpp)** | Header-only C++20 companion to radonlab with adjoint algorithmic differentiation and exact second-order Greeks                         | <img src="https://img.shields.io/badge/C%2B%2B-0a1f6e?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"> |

<a name="notebooks"></a>

<img src="https://raw.githubusercontent.com/QuantSingularity/.github/main/profile/assets/notebooks.svg" alt="Quantitative Methods &amp; Notebooks, 21 repositories" width="100%">

Reproducible Jupyter notebooks covering stochastic modeling, option pricing, machine learning finance, and time series analysis.

<details>
<summary><b>Show all 21 notebook repositories</b></summary>
<br>

| Project                                                                                                                                            | Description                                                                                                                                                                                           |                                                           Language                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------: |
| **[Trading-Bots](https://github.com/QuantSingularity/Trading-Bots)**                                                                               | Three ML trading bot notebooks: DQN on forex, RF/XGBoost/LSTM ensemble on gold, and regime detection on crude oil                                                                                     | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Crude-Oil-Risk-Modeling](https://github.com/QuantSingularity/Crude-Oil-Risk-Modeling)**                                                         | Three-part crude oil risk study: from-scratch HMM regime detection, belief network learning, and trading simulation                                                                                   | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Meridian-Quantitative-Research-Atlas](https://github.com/QuantSingularity/Meridian)**                                                           | End-to-end quantitative equity research atlas covering alpha decay, factor models, regime detection, execution costs, and risk management across 70+ S&P 500 stocks                                   | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Long-Short-Equity-Factor-Pipeline](https://github.com/QuantSingularity/Long-Short-Equity-Factor-Pipeline)**                                     | Dollar-neutral long/short equity strategy with composite factor signals, quintile portfolio construction, and full backtesting                                                                        | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Mean-Variance-BlackLitterman-Portfolio-Optimization](https://github.com/QuantSingularity/Mean-Variance-BlackLitterman-Portfolio-Optimization)** | Full institutional portfolio construction pipeline covering mean-variance optimization, Fama-French five-factor attribution, Monte Carlo convergence analysis, and Black-Litterman view incorporation | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Kelly-ML-Portfolio-Optimization](https://github.com/QuantSingularity/Kelly-ML-Portfolio-Optimization)**                                         | Kelly criterion portfolio optimization enhanced with Marčenko-Pastur denoising, hierarchical risk parity, market-factor detoning, and walk-forward cross-validation                                   | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[LSTM-Walk-Forward-Leakage-Backtesting](https://github.com/QuantSingularity/LSTM-Walk-Forward-Leakage-Backtesting)**                             | Proper walk-forward validation and leakage prevention for LSTM backtests                                                                                                                              | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[LSTM-Attention-Forecasting-Benchmark](https://github.com/QuantSingularity/LSTM-Attention-Forecasting-Benchmark)**                               | Attention-augmented LSTM benchmarked against GARCH and naive baselines for equity price forecasting                                                                                                   | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Stochastic-Volatility-And-Interest-Rate-Modeling](https://github.com/QuantSingularity/Stochastic-Volatility-And-Interest-Rate-Modeling)**       | Stochastic models for volatility and interest rate dynamics                                                                                                                                           | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Binomial-Trinomial-Asian-Option-Pricing](https://github.com/QuantSingularity/Binomial-Trinomial-Asian-Option-Pricing)**                         | Lattice methods for exotic option valuation                                                                                                                                                           | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[LDA-SVM-Neural-Network-ML-Finance](https://github.com/QuantSingularity/LDA-SVM-Neural-Network-ML-Finance)**                                     | Comparative study of LDA, SVM, and neural networks on financial data                                                                                                                                  | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Heston-Merton-LSMC-Barrier-Options-Pricing](https://github.com/QuantSingularity/Heston-Merton-LSMC-Barrier-Options-Pricing)**                   | Heston and Merton models with least squares Monte Carlo for barrier options                                                                                                                           | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[CNN-MLP-GAF-Deep-Learning-Finance](https://github.com/QuantSingularity/CNN-MLP-GAF-Deep-Learning-Finance)**                                     | CNN and MLP architectures with Gramian Angular Fields for financial prediction                                                                                                                        | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Neural-Network-Financial-Forecasting](https://github.com/QuantSingularity/Neural-Network-Financial-Forecasting)**                               | Feedforward neural networks applied to financial time series forecasting                                                                                                                              | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Cointegration-And-Multicollinearity-Analysis](https://github.com/QuantSingularity/Cointegration-And-Multicollinearity-Analysis)**               | Statistical analysis of cointegrated relationships and multicollinearity                                                                                                                              | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Lasso-Kmeans-PCA-ML-Finance](https://github.com/QuantSingularity/Lasso-Kmeans-PCA-ML-Finance)**                                                 | Dimensionality reduction and clustering for financial feature engineering                                                                                                                             | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Hyperparameter-BiasVariance-Ensemble](https://github.com/QuantSingularity/Hyperparameter-BiasVariance-Ensemble)**                               | Systematic hyperparameter tuning with bias-variance decomposition and ensembling                                                                                                                      | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Hidden-Markov-Regime-Switching-Portfolio](https://github.com/QuantSingularity/Hidden-Markov-Regime-Switching-Portfolio)**                       | Regime-switching models using hidden Markov models for dynamic allocation                                                                                                                             | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[LSTM-Multi-Asset-Portfolio-Forecasting](https://github.com/QuantSingularity/LSTM-Multi-Asset-Portfolio-Forecasting)**                           | LSTM networks for forecasting returns across multiple asset classes                                                                                                                                   | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Time-Series-Modeling-Best-Practices](https://github.com/QuantSingularity/Time-Series-Modeling-Best-Practices)**                                 | Comprehensive guide to time series modeling methodologies in finance                                                                                                                                  | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |
| **[Market-Data-Exploration-And-Factor-Analysis](https://github.com/QuantSingularity/Market-Data-Exploration-And-Factor-Analysis)**                 | Exploratory data analysis and factor modeling on market microstructure data                                                                                                                           | <img src="https://img.shields.io/badge/Jupyter-0a1f6e?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |

</details>

## Contributions and Collaboration

Contributions and collaborations are welcome and reviewed with emphasis on reproducibility, testing, and security.

To contribute:

1. Open an issue describing the proposal.
2. Fork the repository and create a branch.
3. Submit a pull request with tests and documentation.

For collaboration, demo requests, or partnerships, reach out via LinkedIn.

<p align="center">
  <a href="https://quantsingularity.github.io/Ledger/"><img src="https://img.shields.io/badge/Explore_the_full_index-0a1f6e?style=for-the-badge" alt="Explore the full index"></a>
  <a href="https://www.linkedin.com/company/quantsingularity"><img src="https://img.shields.io/badge/Collaborate_with_us-0a1f6e?style=for-the-badge" alt="Collaborate with us"></a>
</p>
