# Deepak Kumar Yadav

🚀 **[View My Website](https://d-k-y.github.io/D-K-Y/)**

**Engineering Leader | Backend Systems Specialist | Tech Optimist**

---

## About Me

I’m an engineering leader who enjoys building high-performance software and helping teams deliver reliable, scalable systems. My work spans backend development, system architecture, cloud-native platforms, and engineering leadership, with hands-on experience in C++, Python, Go, and Linux.

I’ve contributed to large-scale products across telecom, financial data, and retail analytics. I care about thoughtful architecture, pragmatic problem-solving, mentoring engineers, and creating systems that perform well in the real world.

## Parquet Profiler

[Parquet Profiler](https://github.com/D-K-Y/ParquetProfiler-Distribution) is a native Windows application for browsing and profiling
local Parquet files. It includes DuckDB, so you do not need to install a
database, Python, or any other dependencies.

### Download and install

Requires Windows 10 or 11 on an x64 or ARM64 computer. To check your
architecture, open **Settings > System > About** and look at **System type**.

Download and run one installer:

- [Download for Windows x64](https://github.com/D-K-Y/ParquetProfiler-Distribution/releases/latest/download/ParquetProfiler-Windows-x64-Setup.exe)
- [Download for Windows ARM64](https://github.com/D-K-Y/ParquetProfiler-Distribution/releases/latest/download/ParquetProfiler-Windows-ARM64-Setup.exe)

Follow the setup prompts, then launch **Parquet Profiler** from the Start menu.
The installer includes the application and DuckDB library; only the setup EXE
needs to be downloaded. Uninstall it through Windows **Installed apps** (or
**Apps & features**). To choose an older version, visit the
[releases page](https://github.com/D-K-Y/ParquetProfiler-Distribution/releases).

#### Windows SmartScreen and download verification

The current installers are **unsigned**. Microsoft Edge or Windows SmartScreen
may therefore display an unknown-publisher or uncommon-download warning.
Download only from this project's public releases page, and do not run the file
if you do not trust its source. Signing with a trusted code-signing certificate
can identify the publisher, but a newly signed file can still show a warning
until it builds reputation. See
[Microsoft's SmartScreen guidance](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

To check that a download matches the file listed on the release page, run the
following in PowerShell, replacing the path with the downloaded installer's path:

```powershell
Get-FileHash -Algorithm SHA256 "C:\path\to\ParquetProfiler-Windows-x64-Setup.exe"
```

Compare the result with the SHA-256 checksum for the matching architecture and
version in that [release's notes](https://github.com/D-K-Y/ParquetProfiler-Distribution/releases).
A matching checksum checks against accidental corruption or a mismatch with the
listed file; it does not independently establish the publisher's identity.

### Screenshots

**Browse data and metadata**

![Data worksheet and file metadata](https://raw.githubusercontent.com/D-K-Y/ParquetProfiler-Distribution/main/docs/images/data-view.png)

**Filter and sort a column**

![Column filter with selected values and sorting controls](https://raw.githubusercontent.com/D-K-Y/ParquetProfiler-Distribution/main/docs/images/column-filter.png)

**Compare files and review null percentages**

![Analysis report and null-percentage chart](https://raw.githubusercontent.com/D-K-Y/ParquetProfiler-Distribution/main/docs/images/analysis-report.png)

### Using the application

1. Select **Open file** in the top command bar and choose a local Parquet file.
2. Browse the read-only worksheet. The **Row** column numbers the current
   result, including filtered results. Use **Previous** and **Next** below the
   worksheet to change pages.
3. Enter text and select **Search** to search across all columns. Search is
   case-insensitive and includes the textual representation of nested values.
   Click a column header's dropdown to search and select values, clear its
   filter, or sort ascending or descending. Value lists are paged and searched
   across the file. **Select all** and **Select none** affect the entire
   column, including values on other pages. Filters on different columns and
   the main search are combined; SQL NULL and empty strings are distinct.
4. Use the selector on the right to view file metadata, Parquet schema, row
   group metadata, key-value metadata, or a column profile. This does not
   replace the data table; the two tables have independent paging controls.
5. Click a cell in either table to inspect and copy its complete text in the
   selected-cell panel. SQL NULL is displayed as `NULL`; click the cell to
   distinguish it from the literal text `NULL`. Embedded NUL characters are
   displayed as the visible symbol U+2400.

The status line at the bottom shows the selected file name and the current
page. The file stays in its original location; its full path is available in
**File metadata**.

Tables show up to 200 rows per page; the full-file profile is not paged.
Profiling scans the whole file and DuckDB's distinct counts are approximate.
Search and later pages can also take time; use **Cancel** to interrupt an
operation. Data is read on demand rather than loading the entire file into the
grid. DuckDB's memory limit is 512 MB and it may use temporary disk space. Very
large values, file metadata, or engine overhead can require additional memory.
Encrypted or unsupported Parquet variants produce an error.

### Analyze and compare files

1. Set **Null diff %** to a threshold from 0 to 100 percentage points
   (the default is 10).
2. Select **Analyze files**, then select one to three Parquet files.
3. If you selected multiple files, choose one of them as the baseline.
   The report shows per-file and total rows and sizes, column profiles, and
   differences in row counts, file sizes, column names, data types, and null
   rates. The table separates findings, baseline and current values, and column
   statistics; scroll horizontally to see every field and the full file path.
   File numbers distinguish files with the same name. Column names are compared
   case-sensitively.
   The null-percentage chart uses exact null counts and a 0-100% scale. Select
   a file and use **Prev cols** / **Next cols** to see all its columns. An
   empty file shows **N/A**, not 0%.
4. Choose **Export HTML** to save the complete report. Use **Data view** and
   **Report view** to switch between the report and an already-open file.
   The report contains full file paths and column statistics, which may be
   sensitive.

Null-rate differences are calculated from exact counts and flagged when they
are nonzero and meet or exceed the chosen threshold. An empty file has no
defined null rate. A difference is not necessarily a data-quality problem.
Distinct counts and quantiles are approximate. Analysis scans files sequentially, including
full-file scans for column statistics; large files may take time and temporary
disk space. Use **Cancel** to stop. If a file fails or analysis is cancelled,
no partial report is produced; the last completed report remains available.

### Usage examples

These examples use illustrative file and column names; substitute your own.

#### Find and inspect a value

1. Select **Open file** and choose `orders.parquet`.
2. Enter `london` in the search box and select **Search**. Matching is
   case-insensitive and searches across columns.
3. Use **Next** and **Previous** below the worksheet to browse matching rows.
   Click a cell to inspect and copy its complete value in **Selected cell**.
4. Clear the search box and select **Search** to remove the text search.
   Any column filters remain active until cleared separately.

#### Filter and sort a column

1. Open `orders.parquet` and click the dropdown in the `status` column header.
2. Search the value list for `shipped`, use **Select none**, then select the
   `shipped` value and apply the filter.
3. Open the `order_date` column dropdown and choose ascending or descending
   sorting. Column filters and the main search work together.
4. Open the `status` dropdown again and clear its filter when finished.

#### Profile one file

1. Select **Analyze files** and choose `customers.parquet`.
2. Review row count and file size, then scroll through the **Profile** rows for
   each column's data type, null count, null percentage, minimum, maximum, and
   approximate distinct count.
3. Check the null-percentage chart. Use **Next cols** to see additional columns,
   and **Prev cols** to return.
4. Select **Export HTML** to save the complete report, including the chart.

#### Compare two or three files

1. Put the files to compare in the same folder. Set **Null diff %** to `10`.
2. Select **Analyze files**, choose `january.parquet` and `february.parquet`
   (and optionally a third file), then choose `january.parquet` as the baseline.
3. Review the **Difference** rows and their **Baseline** and **Current**
   values for changes in row count, size, columns, types, and null rates.
4. Select each file in the chart's file selector to compare its null
   percentages. For example, a change from 5% to 20% is a difference of 15
   percentage points, so it is flagged at the threshold of 10.
5. Export the report to HTML if you need to share the results. Review it first:
   it includes full file paths and column statistics.

### License

Parquet Profiler is licensed under the [MIT License](https://github.com/D-K-Y/ParquetProfiler-Distribution/blob/main/LICENSE). DuckDB and its
third-party components have their own [license notices](https://github.com/D-K-Y/ParquetProfiler-Distribution/tree/main/LICENSES), which are
also included with the installer.

---

*Let’s connect and build something impactful together!*
