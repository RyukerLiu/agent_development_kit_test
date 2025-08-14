# 多工具代理 (Multi-Tool Agent)

這是一個使用 Google Agent Development Kit (ADK) 建立的多工具代理專案，能夠回答關於城市時間和天氣的問題。

## 專案結構

```
multi_tool_agent/
├── __init__.py
├── agent.py
└── .env
```

## 設定與安裝

請依照以下步驟設定您的開發環境並安裝必要的依賴項：

1.  **建立並啟用虛擬環境 (推薦)**：

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate  # macOS/Linux
    # .venv\Scripts\activate.bat  # Windows CMD
    # .venv\Scripts\Activate.ps1 # Windows PowerShell
    ```

2.  **安裝 Google ADK**：

    在虛擬環境啟用後，安裝 ADK 函式庫：

    ```bash
    .venv/bin/pip install google-adk
    ```

3.  **配置 API 密鑰**：

    從 Google AI Studio 獲取您的 Gemini API 密鑰。然後，編輯 `multi_tool_agent/.env` 檔案，並將您的 API 密鑰貼入其中：

    ```
    GOOGLE_GENAI_USE_VERTEXAI=FALSE
    GOOGLE_API_KEY=您的實際API密鑰
    ```

    請將 `您的實際API密鑰` 替換為您從 Google AI Studio 獲取的 API 密鑰。

## 執行代理

您可以透過以下命令執行代理：

*   **透過網頁介面執行 (推薦)**：

    ```bash
    .venv/bin/adk web
    ```

    這將啟動一個本地網頁伺服器，您可以在瀏覽器中與代理互動。

*   **直接執行代理**：

    ```bash
    .venv/bin/adk run
    ```

*   **作為 API 伺服器執行**：

    ```bash
    .venv/bin/adk api_server
    ```

## 代理功能

此代理包含以下工具：

*   `get_weather(city: str)`：獲取指定城市的天氣報告。
*   `get_current_time(city: str)`：獲取指定城市的當前時間。

代理被設定為回答關於城市時間和天氣的問題。