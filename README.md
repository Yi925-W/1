# 1
RISC-V 项目
```mermaid
graph LR
    %% 样式定义
    classDef stage fill:#8A9A5B,stroke:#333,stroke-width:2px,color:#fff;
    classDef reg_pipe fill:#A9BCD0,stroke:#333,stroke-width:2px;
    classDef mem_cache fill:#F4A261,stroke:#333,stroke-width:2px;
    classDef ctrl_hazard fill:#E76F51,stroke:#333,stroke-width:2px,color:#fff;
    classDef core_logic fill:#E9C46A,stroke:#333,stroke-width:2px;
    classDef ext_bus fill:#D62828,stroke:#333,stroke-width:2px,color:#fff;

    %% 冒险与停顿控制器
    Hazard[Hazard Unit\nStall & Flush Controller]:::ctrl_hazard

    %% Stage IF ------------------------------------
    subgraph STAGE_IF [1. Instruction Fetch]
        direction TB
        PC[PC Reg]:::core_logic
        IF[rv32i_fetch\n+ BTB / 预取]:::stage
        ICache[I-Cache]:::mem_cache
    end

    %% Pipeline Reg 1
    IF_ID[IF / ID\nPipeline Reg]:::reg_pipe

    %% Stage ID ------------------------------------
    subgraph STAGE_ID [2. Instr. Decode & Reg Fetch]
        direction TB
        ID[rv32i_decoder]:::stage
        RegFile[rv32i_regfile\n32 Registers]:::core_logic
        CSR[rv32i_csr\n特权/异常控制]:::core_logic
    end

    %% Pipeline Reg 2
    ID_EX[ID / EX\nPipeline Reg]:::reg_pipe

    %% Stage EX ------------------------------------
    subgraph STAGE_EX [3. Execute & Addr Calc]
        direction TB
        EX[rv32i_execute]:::stage
        ALU[ALU & \nrv32i_muldiv]:::core_logic
    end

    %% Pipeline Reg 3
    EX_MEM[EX / MEM\nPipeline Reg]:::reg_pipe

    %% Stage MEM ------------------------------------
    subgraph STAGE_MEM [4. Memory Access]
        direction TB
        MEM[rv32i_memory]:::stage
        DCache[D-Cache]:::mem_cache
    end

    %% Pipeline Reg 4
    MEM_WB[MEM / WB\nPipeline Reg]:::reg_pipe

    %% Stage WB ------------------------------------
    subgraph STAGE_WB [5. Write Back]
        WB[rv32i_core 顶层 MUX\n写回选择器]:::stage
    end

    %% 外部存储与总线 ------------------------------
    AXI[AXI4-Lite Wrapper \n & Main Memory]:::ext_bus

    %% ================= 连线逻辑 =================

    %% 1. 主数据通路 (黑色实线)
    PC --> IF
    IF <--> ICache
    IF --> IF_ID
    IF_ID --> ID
    ID <-->|Read Rs1/Rs2| RegFile
    ID <-->|Read/Write CSR| CSR
    ID --> ID_EX
    ID_EX --> EX
    EX <-->|Op| ALU
    EX --> EX_MEM
    EX_MEM --> MEM
    MEM <--> DCache
    MEM --> MEM_WB
    MEM_WB --> WB
    WB -->|Write Rd| RegFile

    %% AXI 接口通信
    ICache <-->|指令请求/读取| AXI
    DCache <-->|数据读写| AXI

    %% 2. 停顿与冲刷控制 (红色虚线 - 对应原图红色线)
    Hazard -.-x|Stall / Flush| PC
    Hazard -.-x|Stall / Flush| IF_ID
    Hazard -.-x|Flush| ID_EX
    Hazard -.-x|Flush| EX_MEM

    %% 将 IF 阶段的分支预测失败/跳跃信号传给 Hazard Unit
    EX -.-x|Branch Mispredict| Hazard

    %% 3. 数据旁路 Forwarding (橙色虚线 - 对应原图橙色线)
    EX_MEM -.->|Data Forwarding| EX
    MEM_WB -.->|Data Forwarding| EX

    %% 连线样式控制
    linkStyle 16,17,18,19,20 stroke:#E76F51,stroke-width:2px,stroke-dasharray: 5 5;
    linkStyle 21,22 stroke:#F4A261,stroke-width:2px,stroke-dasharray: 5 5;
