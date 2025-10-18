# Azure Development 實作教學：使用 Managed Identity 訪問 Key Vault

## 📋 項目概述

本項目是一個 Azure 開發課程示例，演示如何使用 **Azure Managed Identity** 在 ASP.NET Core Web 應用中安全地訪問 **Azure Key Vault** 中的秘密信息（如數據庫密碼）。

此示例展示了現代 Azure 安全最佳實踐，無需管理和存儲密鑰或連接字符串。

### 🎯 核心概念

- **Managed Identity**: Azure 提供的托管身份驗證，使應用無需存儲憑證
- **Key Vault**: Azure 提供的安全秘密存儲服務
- **Azure RBAC**: 基於角色的訪問控制
- **ASP.NET Core Razor Pages**: 用於建立 Web 應用的框架

---

## 🏗️ 項目結構

```
HOL-WebAppAccess2KeyVault/
├── Pages/                              # Razor Pages 頁面
│   ├── Index.cshtml.cs                 # 主頁邏輯 (Key Vault 訪問)
│   ├── Index.cshtml                    # 主頁視圖
│   ├── Privacy.cshtml.cs
│   ├── Privacy.cshtml
│   └── Shared/
│       └── _Layout.cshtml              # 共享布局
├── Properties/
│   └── launchSettings.json             # 啟動配置
├── wwwroot/                            # 靜態文件
├── Program.cs                          # 應用程序入口
├── Startup.cs                          # 依賴注入和中間件配置
├── appsettings.json                    # 應用配置
├── appsettings.Development.json        # 開發環境配置
├── az204-WebappAccessKeyvaultWithManagedIdentity.csproj  # 項目配置
└── README.md                           # 本文件
```

---

## 🔑 核心文件詳解

### 1. **Program.cs** - 應用程序入口點

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        CreateHostBuilder(args).Build().Run();
    }

    public static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureWebHostDefaults(webBuilder =>
            {
                webBuilder.UseStartup<Startup>();
            });
}
```

**作用**:
- 應用程序的進入點
- 創建 Host Builder（主機構建器）
- 配置 Web 主機使用 `Startup.cs` 進行初始化

---

### 2. **Startup.cs** - 依賴注入與中間件配置

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfiguration Configuration { get; }

    // 添加應用服務
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddRazorPages();
    }

    // 配置 HTTP 請求管道
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }
        else
        {
            app.UseExceptionHandler("/Error");
            app.UseHsts();
        }

        app.UseHttpsRedirection();
        app.UseStaticFiles();
        app.UseRouting();
        app.UseAuthorization();

        app.UseEndpoints(endpoints =>
        {
            endpoints.MapRazorPages();
        });
    }
}
```

**關鍵部分**:

| 方法 | 說明 |
|------|------|
| `ConfigureServices()` | 注冊應用所需的服務（依賴注入容器） |
| `Configure()` | 配置 HTTP 請求管道（中間件順序） |
| `AddRazorPages()` | 添加 Razor Pages 支持 |
| `UseHttpsRedirection()` | 強制 HTTPS |
| `UseAuthorization()` | 啟用授權中間件 |
| `MapRazorPages()` | 映射 Razor Pages 路由 |

---

### 3. **Index.cshtml.cs** - 核心邏輯：訪問 Key Vault

這是項目的**核心文件**，演示了如何使用 Managed Identity 安全地訪問 Key Vault：

```csharp
using Azure.Identity;                    // Managed Identity 提供者
using Azure.Security.KeyVault.Secrets;  // Key Vault 秘密客戶端
using Azure.Core;                        // Azure 核心類

public class IndexModel : PageModel
{
    private readonly ILogger<IndexModel> _logger;
    private readonly IConfiguration _configuration;
    public string secretValue { get; set; }

    public IndexModel(ILogger<IndexModel> logger, IConfiguration configuration)
    {
        _logger = logger;
        _configuration = configuration;
    }
```

**依賴注入**:
- `ILogger`: 用於記錄
- `IConfiguration`: 用於讀取配置文件（appsettings.json）

#### **OnGet() 方法 - 訪問 Key Vault**

```csharp
public void OnGet()
{
    // 1️⃣ 從配置中讀取 Key Vault 名稱
    var keyValueName = _configuration["KeyVault:Name"];  // 值: "kv20210109"
    
    // 2️⃣ 配置重試策略
    SecretClientOptions options = new SecretClientOptions()
    {
        Retry =
        {
            Delay = TimeSpan.FromSeconds(2),           // 初始延遲：2秒
            MaxDelay = TimeSpan.FromSeconds(16),        // 最大延遲：16秒
            MaxRetries = 5,                             // 最多重試：5次
            Mode = RetryMode.Exponential                // 指數退避重試
        }
    };

    // 3️⃣ 創建 Key Vault 秘密客戶端
    // DefaultAzureCredential 使用 Managed Identity 進行身份驗證
    var client = new SecretClient(
        new Uri($"https://{keyValueName}.vault.azure.net/"),  // Key Vault URI
        new DefaultAzureCredential(),                          // 使用 Managed Identity
        options
    );

    // 4️⃣ 從 Key Vault 檢索秘密
    KeyVaultSecret secret = client.GetSecret("DatabasePassword");
    
    // 5️⃣ 在視圖中顯示秘密值
    this.secretValue = secret.Value;
}
```

**逐步解析**:

1. **讀取配置**
   ```csharp
   var keyValueName = _configuration["KeyVault:Name"];
   ```
   - 從 `appsettings.json` 中讀取 Key Vault 名稱
   - 優勢：無需硬編碼，易於環境切換

2. **配置重試策略**
   ```csharp
   SecretClientOptions options = new SecretClientOptions()
   {
       Retry = { ... }  // 指數退避重試
   }
   ```
   - **為什麼需要重試？**
     - 網絡波動
     - 暫時的服務不可用
     - 速率限制
   - **指數退避**：第1次重試等2秒，第2次等4秒，依此類推（最多16秒）

3. **創建 SecretClient**
   ```csharp
   new SecretClient(uri, new DefaultAzureCredential(), options)
   ```
   - `DefaultAzureCredential()`: **關鍵！** 使用 Managed Identity 自動身份驗證
     - 無需存儲密鑰
     - 自動處理令牌刷新
     - 在本地開發時使用 Azure CLI 憑據
     - 在 Azure 應用中使用 Managed Identity

4. **檢索秘密**
   ```csharp
   client.GetSecret("DatabasePassword")
   ```
   - 從 Key Vault 檢索名稱為 "DatabasePassword" 的秘密

5. **使用秘密**
   ```csharp
   this.secretValue = secret.Value;
   ```
   - 將秘密值賦值給屬性，在視圖中顯示

---

### 4. **appsettings.json** - 配置文件

```json
{
  "KeyVault": {
    "Name": "kv20210109"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*"
}
```

**配置說明**:

| 配置項 | 值 | 說明 |
|--------|-----|------|
| `KeyVault:Name` | `kv20210109` | Azure Key Vault 的名稱 |
| `Logging:LogLevel:Default` | `Information` | 默認日誌級別 |
| `AllowedHosts` | `*` | 允許的主機（`*` = 所有主機） |

**最佳實踐**：
- 敏感信息不存儲在 `appsettings.json` 中
- 在本地開發使用 `appsettings.Development.json`
- 在 Azure 應用中使用 Application Settings 或 Key Vault

---

### 5. **az204-WebappAccessKeyvaultWithManagedIdentity.csproj** - 項目配置

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <RootNamespace>az204_WebappAccessKeyvaultWithManagedIdentity</RootNamespace>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Azure.Identity" Version="1.13.0" />
    <PackageReference Include="Azure.Security.KeyVault.Secrets" Version="4.7.0" />
  </ItemGroup>

</Project>
```

**NuGet 依賴**:

| 包 | 版本 | 用途 |
|-----|------|------|
| `Azure.Identity` | 1.13.0 | 提供 Managed Identity 身份驗證 |
| `Azure.Security.KeyVault.Secrets` | 4.7.0 | Key Vault 秘密管理客戶端 |

---

## 🔐 Managed Identity 流程圖

```
┌─────────────────────────────────────────────────────────────┐
│                      ASP.NET Core Web App                    │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Index.cshtml.cs                                     │   │
│  │                                                      │   │
│  │  new DefaultAzureCredential() ────┐                 │   │
│  │                                  │                  │   │
│  │  new SecretClient(uri, cred) ←───┤                 │   │
│  │                                  │                  │   │
│  │  client.GetSecret("DB_Pass") ←───┤                 │   │
│  └──────────────────────────────────┼──────────────────┘   │
│                                    │                        │
└────────────────────────────────────┼────────────────────────┘
                                    │
                    ┌───────────────┘
                    │
                    ▼ (使用 Managed Identity Token)
        ┌─────────────────────────────────┐
        │    Azure AD (Microsoft Entra ID) │
        │  (驗證 Managed Identity)        │
        └────────────┬────────────────────┘
                    │
                    │ (頒發存取令牌)
                    ▼
        ┌─────────────────────────────────┐
        │     Azure Key Vault              │
        │ (kv20210109.vault.azure.net)    │
        │                                  │
        │ 存儲秘密:                       │
        │ - DatabasePassword: ***        │
        │ - ApiKey: ***                  │
        └─────────────────────────────────┘
```

---

## 🚀 部署到 Azure 的步驟

### 前置條件
- Azure 訂閱
- Azure CLI 已安裝
- Visual Studio 或 VS Code

### 步驟

#### 1. 創建 Key Vault
```bash
az keyvault create --resource-group myResourceGroup \
                   --name kv20210109 \
                   --location eastus
```

#### 2. 添加秘密到 Key Vault
```bash
az keyvault secret set --vault-name kv20210109 \
                       --name DatabasePassword \
                       --value "YourSecretPassword123!"
```

#### 3. 創建 Web App（帶 Managed Identity）
```bash
az appservice plan create --name myAppServicePlan \
                          --resource-group myResourceGroup \
                          --sku B1 --is-linux

az webapp create --resource-group myResourceGroup \
                 --plan myAppServicePlan \
                 --name myWebApp \
                 --runtime "DOTNET|6.0"

# 啟用 Managed Identity
az webapp identity assign --resource-group myResourceGroup \
                          --name myWebApp
```

#### 4. 授予 Web App 訪問 Key Vault 的權限
```bash
# 獲取 Web App 的 Managed Identity
PRINCIPAL_ID=$(az webapp identity show --resource-group myResourceGroup \
                                       --name myWebApp \
                                       --query principalId -o tsv)

# 授予 Key Vault 秘密讀取權限
az keyvault set-policy --name kv20210109 \
                       --object-id $PRINCIPAL_ID \
                       --secret-permissions get list
```

#### 5. 部署應用
```bash
dotnet publish -c Release
az webapp deployment source config-zip --resource-group myResourceGroup \
                                       --name myWebApp \
                                       --src myapp.zip
```

---

## 🧪 本地開發

### 本地運行
```bash
dotnet run
```

應用將在 `https://localhost:5001` 運行

### 本地身份驗證
本地開發時，`DefaultAzureCredential` 會按以下順序嘗試身份驗證：
1. 環境變量
2. Visual Studio 已登錄用戶
3. Azure CLI 已登錄用戶
4. Visual Studio Code 已登錄用戶
5. 托管標識（在 Azure 中）

**本地設置 Azure CLI**：
```bash
az login
```

---

## 🔒 安全性最佳實踐

| 最佳實踐 | 說明 | 本項目實現 |
|--------|------|----------|
| 不硬編碼秘密 | ✅ | 秘密存儲在 Key Vault |
| 使用 Managed Identity | ✅ | `DefaultAzureCredential()` |
| 配置集中化 | ✅ | `appsettings.json` + `IConfiguration` |
| 使用 RBAC | ✅ | 為 Web App 分配特定角色 |
| 啟用審計日誌 | ⚠️ | Key Vault 診斷設置 |
| 密鑰輪換 | ⚠️ | 定期更新秘密 |
| 使用 HTTPS | ✅ | `app.UseHttpsRedirection()` |

---

## 📚 關鍵概念總結

### Managed Identity
- **什麼是**：Azure 提供的托管身份驗證
- **優勢**：無需管理密鑰和密碼
- **類型**：
  - 系統分配（System-assigned）：與資源生命周期相同
  - 用戶分配（User-assigned）：獨立生命周期

### Azure RBAC
- **基於角色的訪問控制**
- 為 Managed Identity 分配 `Key Vault Secrets User` 角色
- 遵循最小權限原則

### Key Vault
- **安全秘密存儲**
- 支持秘密、密鑰、證書
- 提供訪問日誌和審計

### Azure SDK for .NET
- `Azure.Identity`: 身份驗證
- `Azure.Security.KeyVault.Secrets`: 秘密管理
- `Azure.Core`: 核心功能

---

## 🐛 常見問題排查

### 問題：無法連接到 Key Vault
```
Azure.RequestFailedException: AuthorizationFailed
```
**解決**：
- 檢查 Managed Identity 是否已啟用
- 檢查 Web App 是否有 Key Vault 讀取權限
- 檢查 Key Vault 名稱是否正確

### 問題：本地開發無法身份驗證
```
Azure.Identity.AuthenticationFailedException
```
**解決**：
- 運行 `az login` 進行身份驗證
- 在 Visual Studio 中登錄 Azure 帳戶

### 問題：秘密不存在
```
Azure.RequestFailedException: Secret not found
```
**解決**：
- 檢查秘密名稱拼寫
- 確認秘密已添加到 Key Vault

---

## 📖 更多資源

- [Azure Managed Identity 文檔](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/)
- [Azure Key Vault 文檔](https://docs.microsoft.com/en-us/azure/key-vault/)
- [Azure SDK for .NET](https://github.com/Azure/azure-sdk-for-net)
- [ASP.NET Core 文檔](https://docs.microsoft.com/en-us/aspnet/core/)
- [Azure 安全最佳實踐](https://docs.microsoft.com/en-us/azure/security/fundamentals/)

---

## 📝 版本信息

- **.NET 版本**: .NET 6.0
- **Azure.Identity**: 1.13.0
- **Azure.Security.KeyVault.Secrets**: 4.7.0
- **ASP.NET Core**: 6.0

---

## 👨‍🎓 課程學習目標

通過本項目，您將學到：

✅ 如何使用 Azure Managed Identity 進行身份驗證
✅ 如何安全地存儲和檢索秘密
✅ ASP.NET Core 依賴注入和配置模式
✅ Azure 安全最佳實踐
✅ 如何部署 .NET 應用到 Azure App Service
✅ RBAC 和最小權限原則

---

## 📄 授權

此項目用於教育目的。

---

**最后更新**: 2025年10月18日
