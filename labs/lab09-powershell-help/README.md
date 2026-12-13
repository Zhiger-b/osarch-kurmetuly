# Lab 9 — The help-system scavenger hunt

Pair:Bolat Zhiger    Driver first half: Bolat Zhiger
Machine: PC
Date: 13.12.2026

## What I did

### Q1

**Answer:** `Stop-Service` with `-Force`, which stops the service even when other services depend on it.  
**Path:** `Get-Command *service*` → `Get-Help Stop-Service -Examples` → `Get-Help Stop-Service -Parameter Force`

### Q2

**Answer:** `Get-Command -Noun Process`  
**Path:** `Get-Help Get-Command -Parameter Noun` → `Get-Command -Noun Process`

### Q3

**Answer:** `-Recurse` goes into subfolders, and `-Depth` limits how many levels deep it goes.  
**Path:** `Get-Help Get-ChildItem -Parameter Recurse` → `Get-Help Get-ChildItem -Parameter Depth`

### Q4

**Answer:** `Get-ChildItem -Hidden`. Plain `-Force` shows hidden items alongside normal ones.  
**Path:** `Get-Help Get-ChildItem -Parameter Hidden` → `Get-Help Get-ChildItem -Parameter Force`

### Q5

**Answer:** `?` is `Where-Object`, `%` is `ForEach-Object`, and `sort` is `Sort-Object`.  
**Path:** `Get-Alias ?` → `Get-Alias %` → `Get-Alias sort`

### Q6

**Answer:** `Get-Content` with `-Tail`, e.g. `Get-Content file.txt -Tail 10`.  
**Path:** `Get-Help Get-Content -Parameter Tail`

### Q7

**Answer:** `about_Comparison_Operators` explains the operators. `-ceq` tests equality case-sensitively, while `-eq` ignores case.  
**Path:** `Get-Help about_Operators` → `Get-Help about_Comparison_Operators`

### Q8

**Answer:** `WorkingSet64` (`WorkingSet` in Windows PowerShell) holds the memory the process is using.  
**Path:** `Get-Process | Get-Member -MemberType Property` → find the memory property in the list

### Q9

**Answer:** `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, CPU`  
**Path:** `Get-Help Sort-Object -Examples` → `Get-Help Select-Object -Examples`

### Q10

**Answer:** `Test-NetConnection`, with the `-Port` parameter, e.g. `Test-NetConnection -ComputerName example.com -Port 443`.  
**Path:** `Get-Command *port*` → `Get-Help Test-NetConnection -Parameter Port`

### Q11

**Answer:** `Import-Csv`, with the `-Delimiter` parameter, e.g. `Import-Csv data.csv -Delimiter ';'`.  
**Path:** `Get-Command Import-*` → `Get-Help Import-Csv -Parameter Delimiter`

### Q12

**Answer:** `Get-ExecutionPolicy -List` shows the policy for every scope. The `about_Execution_Policies` topic explains the scopes.  
**Path:** `Get-Help Get-ExecutionPolicy -Parameter List` → `Get-Help about_Execution_Policies`

### Q13

**Answer:** `Get-EventLog -LogName System -Newest 20`. The newer equivalent is `Get-WinEvent -LogName System -MaxEvents 20`.  
**Path:** `Get-Command Get-*Event*` → `Get-Help Get-EventLog -Examples`

### Q14

**Answer:** `Get-Date` returns a `System.DateTime` object. The `AddDays(30)` method gives the date 30 days from now, e.g. `(Get-Date).AddDays(30)`.  
**Path:** `Get-Date | Get-Member -MemberType Method` → find `AddDays`

### Q15

**Answer:** `-WhatIf` shows what a command would do without doing it. It's documented in the `about_Common_Parameters` topic.  
**Path:** `Get-Help about_Common_Parameters`
## Three of them and paragraph

### Q1

**Path:** `help` → `net /?` → `net stop /?` → `sc /?` → `sc stop /?`

### Q2
 
**Path:** `help` → `where /?` → `tasklist /?`

### Q6

**Path:** `help` → `more /?` → `type /?` → `find /?`

For Q1, `Get-Help Stop-Service -Parameter Force` described the switch and its effect on dependent services in one place. `net stop /?` only says how to stop a service. It never mentions dependencies, so I could not prove from the help alone that CMD has no force equivalent. The `sc /?` output lists its verbs, but the dependency behavior is not explained there either.

For Q2, `Get-Help Get-Command -Parameter Noun` showed the exact filter. `help` lists the command names, but nothing in CMD's help says commands are grouped by noun. My answer that no equivalent exists comes from the absence of that grouping in the output, not from a statement in the help.

For Q6, `Get-Help Get-Content -Parameter Tail` gave the switch directly. `more /?` and `type /?` never mention tailing. I concluded that CMD has no equivalent from what those commands don't offer, and I had to combine `find` and `type` to get a workaround, which the help does not show.

The PowerShell help was self-contained for each task. The CMD help required reasoning about what was missing, so my CMD answers are less certain than the PowerShell ones.


## Evidence

- [evidence/cmd-equivalents.txt](evidence/cmd-equivalents.txt) — the cmd eqivalents of pwsh commands
