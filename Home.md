```mermaid
graph TD
    %% 定义样式类
    classDef host fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef client fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,stroke-dasharray: 5 5;
    classDef server fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef external fill:#f3f4f6,stroke:#6b7280,stroke-width:1px;
    classDef user fill:#fce4ec,stroke:#c2185b,stroke-width:2px;

    subgraph User_Layer ["用户层"]
        User(("用户 User")):::user
    end

    subgraph Host_Layer ["MCP Host (AI 应用/助手)"]
        direction TB
        App[AI 应用程序 / IDE]:::host
        LLM[大语言模型 LLM]:::host
        Policy[权限与安全策略]:::host
        
        App --- LLM
        App --- Policy
    end

    subgraph Protocol_Layer ["MCP 协议层 (JSON-RPC 2.0)"]
        direction LR
        MC_Client[MCP Client<br/>(连接管理/序列化)]:::client
    end

    subgraph Server_Layer ["MCP Server (功能提供者)"]
        direction TB
        MS_Instance[MCP Server 实例]:::server
        Res[Resources<br/>(只读数据)]:::server
        Tool[Tools<br/>(可执行操作)]:::server
        Prompt[Prompts<br/>(预设模板)]:::server
        
        MS_Instance --- Res
        MS_Instance --- Tool
        MS_Instance --- Prompt
    end

    subgraph External_Layer ["外部数据与系统"]
        FS[本地文件系统]:::external
        DB[(数据库)]:::external
        API[第三方 API<br/>Slack, GitHub]:::external
        Custom[企业内部系统]:::external
    end

    %% 交互流程连线
    User ==>|1. 发起指令 | App
    App ==>|2. 意图识别 & 工具选择 | LLM
    LLM -.->|3. 决定调用工具 | App
    App ==>|4. 发起请求 (JSON-RPC) | MC_Client
    
    MC_Client <==>|5. 标准协议通信 | MS_Instance
    
    MS_Instance ==>|6. 执行操作/读取 | FS
    MS_Instance ==>|6. 执行操作/读取 | DB
    MS_Instance ==>|6. 执行操作/读取 | API
    MS_Instance ==>|6. 执行操作/读取 | Custom
    
    MS_Instance <==>|7. 返回结果 (Content) | MC_Client
    MC_Client <==>|8. 解析并传递上下文 | LLM
    LLM <==>|9. 生成最终回答 | App
    App ==>|10. 展示结果 | User

    %% 布局优化
    linkStyle 4,5,6,7 stroke:#ff9800,stroke-width:2px;
```
