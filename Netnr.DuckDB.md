# Netnr.DuckDB

基于 [DuckDB.NET 1.5.6.1](https://github.com/Giorgi/DuckDB.NET/releases/tag/1.5.6.1) 源码合并的单一类库，命名空间保持原样（`DuckDB.NET.Native` / `DuckDB.NET.Data`）。

原生库由使用方自行部署，NuGet 包不含任何原生库文件。

## 原生库部署

类库通过 `DuckDBNativeLoader` 注册 P/Invoke 解析器，按以下优先级查找原生库（`duckdb.dll` / `libduckdb.so`）：

1. `DuckDBNativeLoader.SetLibraryPath(path)` 显式指定（须在首次调用 DuckDB 之前）；
2. 环境变量 `DUCKDB_LIBRARY_PATH`（值为原生库文件路径）；
3. 应用根目录（`AppContext.BaseDirectory`）；
4. 应用根目录下的 `runtimes/{rid}/native/`（rid 依次尝试 `{os}-{arch}` 与 `os`）。

```bash
# Linux / macOS
DUCKDB_LIBRARY_PATH=/opt/duckdb/libduckdb.so dotnet YourApp.dll
```

```powershell
# Windows PowerShell
$env:DUCKDB_LIBRARY_PATH = 'D:\path\to\duckdb.dll'
dotnet YourApp.dll
```

代码中显式指定：

```csharp
DuckDB.NET.DuckDBNativeLoader.SetLibraryPath("/path/to/libduckdb.so");
```

路径支持绝对、相对（相对当前工作目录）与 `~` 开头。环境变量指向的文件不存在或无法加载时会直接抛出 `FileNotFoundException` / `DllNotFoundException`，不静默回退。两边都找不到时向 `stderr` 输出一次警告（含已查找路径），便于定位。

原生库请从 DuckDB 官方发布页下载对应平台的 `libduckdb.so` / `duckdb.dll`，放到上述任一位置即可。`dotnet publish` 不会自动携带原生库。

## CentOS7 支持的原生库放到应用根目录
```bash
wget https://r2.netnr.eu.org/assets/bin/libduckdb-v1.5.6.centos7.so -O libduckdb.so
```
