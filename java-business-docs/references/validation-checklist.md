# Validation Checklist

以下命令适合在 PowerShell 中运行，默认当前目录是仓库根目录。按实际输出目录替换路径；这些检查只读，不修改文件。

## 1. Inventory and stale paths

```powershell
rg --files docs/business/<业务域> docs/model
rg -n '旧目录或旧文件名|docs/model/旧业务域' docs
```

旧路径搜索应无结果，除非文档明确记录迁移历史。

## 2. Broken internal links

```powershell
$broken = @()
foreach ($f in Get-ChildItem -Recurse docs -Filter '*.md') {
  foreach ($line in Get-Content -LiteralPath $f.FullName) {
    foreach ($m in [regex]::Matches($line, '\]\((docs/(?:business|model)/[^\)]+)\)')) {
      if (!(Test-Path -LiteralPath $m.Groups[1].Value)) {
        $broken += "$($f.FullName):$($m.Groups[1].Value)"
      }
    }
  }
}
if ($broken.Count -eq 0) { 'internal_doc_links=0' } else { $broken | Sort-Object -Unique }
```

## 3. VO references

业务文档中出现的类名应能点到模型文档；变量名和方法名不要误报为模型引用。

```powershell
$unlinked = @()
foreach ($f in Get-ChildItem -Recurse docs/business -Filter '*.md') {
  $n = 0
  foreach ($line in Get-Content -LiteralPath $f.FullName) {
    $n++
    if ($line -match '(?<![A-Za-z])(?:[A-Z][A-Za-z0-9]+)+VO(?![A-Za-z0-9])' -and
        $line -notmatch '\]\(docs/model/') {
      $unlinked += "$($f.FullName):${n}:$line"
    }
  }
}
if ($unlinked.Count -eq 0) { 'unlinked_vo_refs=0' } else { $unlinked }
```

## 4. Mermaid fences

```powershell
$errors = @()
foreach ($f in Get-ChildItem -Recurse docs/business/<业务域> -Filter '*.md') {
  $text = Get-Content -LiteralPath $f.FullName -Raw
  if (([regex]::Matches($text, '(?m)^```mermaid\s*$')).Count -ne 1) { $errors += "$($f.Name): mermaid block count" }
  if ($text -notmatch '(?m)^flowchart TD\s*$') { $errors += "$($f.Name): missing flowchart TD" }
  if ($text -match '\\n') { $errors += "$($f.Name): use <br/> instead of literal backslash-n" }
  $fenceCount = ([regex]::Matches($text, '(?m)^```(?:[A-Za-z0-9_-]+)?\s*$')).Count
  if (($fenceCount % 2) -ne 0) { $errors += "$($f.Name): unbalanced fences" }
}
if ($errors.Count -eq 0) { 'mermaid_static_check=0' } else { $errors }
```

These checks are static sanity checks, not a replacement for reviewing the generated sequence against the Java implementation.
