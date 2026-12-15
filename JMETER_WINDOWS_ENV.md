# Checklist de Windows Server para Apache JMeter com Java 25

Este checklist prepara um servidor físico ou VM para executar o JMeter diretamente no Windows Server, sem contêiner, usando **`C:\PERFORMANCE`** como pasta base. Os exemplos usam PowerShell 5.1 ou superior; o conteúdo de `setenv.bat` usa sintaxe de arquivo batch.

Executar os diagnósticos com a conta que realizará o teste. Usar uma sessão administrativa somente para instalar ferramentas, preparar permissões ou alterar configurações do Windows.

**Aumentar `-Xmx` não adiciona RAM ao servidor.** É necessário dimensionar o heap e a memória total da JVM, deixando espaço para Windows, agentes e demais processos. Os valores abaixo são pontos de partida para medição, não garantias de capacidade.

## 1. Sistema operacional e compatibilidade com Java 25

- [ ] Registrar edição, versão e build do Windows Server, atualizações, arquitetura, vCPUs e RAM.
- [ ] Identificar a função: injetor de carga, controlador de injetores remotos ou ambos.
- [ ] Selecionar um JDK 25 de 64 bits com atualização de segurança vigente e suporte do fornecedor à versão do Windows Server.
- [ ] Registrar fornecedor e versão exata do JDK, JMeter, plugins e drivers.
- [ ] Validar Java 25 com todos os componentes do JMX: JSR223/Groovy, JDBC, JMS e bibliotecas próprias.
- [ ] Conferir se o servidor tem reinicializações pendentes e evitar atualizações/reinícios durante a medição.

```powershell
$os = Get-CimInstance Win32_OperatingSystem
$machine = Get-CimInstance Win32_ComputerSystem
$os | Select-Object Caption, Version, BuildNumber, OSArchitecture, LastBootUpTime
$machine | Select-Object Manufacturer, Model, NumberOfLogicalProcessors,
    @{Name='RAM_GiB'; Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}}
$PSVersionTable.PSVersion
```

Conferir a matriz do fornecedor escolhido. Como referência, a Oracle publica uma [matriz de sistemas certificados para o JDK 25](https://www.oracle.com/java/technologies/javase/products-doc-jdk25certconfig.html); o suporte de outros fornecedores pode ser diferente.

O requisito mínimo de Java do JMeter não comprova compatibilidade de todos os plugins com Java 25. Conferir as [notas da versão do JMeter](https://jmeter.apache.org/changes.html) e homologar o plano real. Iniciar o JMeter com `-v` é apenas uma verificação inicial. Não substituir isoladamente JARs de Groovy/ASM para contornar incompatibilidades sem validar a combinação completa.

**Contexto deste repositório:** os instaladores Windows existentes usam Java 11/17 e caminhos em `C:\YAMAN`. Também contêm alterações de firewall e TCP. Revisar esses pontos antes de reutilizá-los; este documento descreve o ambiente em `C:\PERFORMANCE` com Java 25.

## 2. Estrutura em C:\PERFORMANCE

Organização sugerida, com caminhos curtos e sem espaços:

```text
C:\PERFORMANCE\
  tools\
    jdk-25\                     JDK 25 homologado
    apache-jmeter\              distribuição completa do JMeter
      bin\setenv.bat            opções locais da JVM
  plans\                        planos .jmx e arquivos incluídos
  data\                         massas CSV e arquivos de entrada
  certs\                        certificados e keystores
  scripts\                      scripts de execução
  results\                      uma subpasta por execução
  temp\                         temporários da conta de execução
```

Os nomes `jdk-25` e `apache-jmeter` representam as pastas reais de instalação. Registrar as versões completas separadamente e preservar as subpastas internas dos pacotes. Adaptar os caminhos se a organização preferir diretórios versionados.

Exemplo para preparar os diretórios de trabalho; instalar/extrair JDK e JMeter separadamente:

```powershell
$performanceRoot = 'C:\PERFORMANCE'
$folders = 'tools', 'plans', 'data', 'certs', 'scripts', 'results', 'temp'
foreach ($folder in $folders) {
    New-Item -ItemType Directory -Path (Join-Path $performanceRoot $folder) -Force |
        Out-Null
}
```

- [ ] Obter os pacotes de fontes oficiais e validar assinatura/checksum conforme a distribuição.
- [ ] Garantir espaço no volume C: para ferramentas, resultados, logs, temporários e pagefile, se localizado nesse volume.
- [ ] Executar com uma conta dedicada, sem privilégios administrativos para a carga.
- [ ] Conceder leitura/execução em ferramentas, planos e dados; conceder modificação apenas nos diretórios necessários, como `results` e `temp`.
- [ ] Restringir acesso a certificados, keystores e massas com dados sensíveis.
- [ ] Evitar unidades de rede mapeadas para tarefas/serviços; usar caminhos locais ou UNC com acesso validado na conta efetiva.

```powershell
Get-PSDrive -Name C
icacls C:\PERFORMANCE
icacls C:\PERFORMANCE\results
icacls C:\PERFORMANCE\certs
```

## 3. JAVA_HOME, JMETER_HOME e variáveis herdadas

Definir as variáveis na sessão que executará o teste. A configuração abaixo afeta esta sessão e seus processos filhos:

```powershell
$env:JAVA_HOME = 'C:\PERFORMANCE\tools\jdk-25'
$env:JMETER_HOME = 'C:\PERFORMANCE\tools\apache-jmeter'
$env:Path = "$env:JAVA_HOME\bin;$env:JMETER_HOME\bin;$env:Path"

if (-not (Test-Path -LiteralPath "$env:JAVA_HOME\bin\java.exe")) {
    throw 'Java nao encontrado no JAVA_HOME configurado.'
}
if (-not (Test-Path -LiteralPath "$env:JMETER_HOME\bin\jmeter.bat")) {
    throw 'JMeter nao encontrado no JMETER_HOME configurado.'
}

Get-Command java -All | Select-Object CommandType, Source
& "$env:JAVA_HOME\bin\java.exe" -version
& "$env:JAVA_HOME\bin\javac.exe" -version
& "$env:JAVA_HOME\bin\java.exe" -XshowSettings:properties -version
& "$env:JMETER_HOME\bin\jmeter.bat" -v
```

- [ ] Confirmar Java **25**, JVM de **64 bits** e caminho esperado nas saídas.
- [ ] Conferir `JAVA_HOME`, `JRE_HOME`, `HEAP`, `GC_ALGO`, `JVM_ARGS`, `JMETER_OPTS`, `JMETER_COMPLETE_ARGS`, `JM_LAUNCH`, `JM_START`, `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS` e `_JAVA_OPTIONS` nos escopos Process, User e Machine.
- [ ] Remover conflitos de versões e opções de heap herdadas dos instaladores antigos.
- [ ] Não divulgar valores de variáveis ou linhas de comando que contenham credenciais.
- [ ] Se houver persistência no escopo Machine/User, reabrir o terminal e reiniciar os processos responsáveis pela execução para que recebam o novo ambiente.
- [ ] No script agendado ou wrapper de serviço, definir os caminhos explicitamente para tornar a execução reproduzível.

## 4. RAM física e orçamento por JVM

```powershell
$memory = Get-CimInstance Win32_OperatingSystem
[pscustomobject]@{
    VisibleRAM_GiB = [math]::Round($memory.TotalVisibleMemorySize / 1MB, 2)
    FreeRAM_GiB    = [math]::Round($memory.FreePhysicalMemory / 1MB, 2)
}
```

As propriedades de memória dessa classe são expressas em KiB; a divisão acima converte para GiB. Trata-se de uma fotografia do sistema, que precisa ser complementada pelo monitoramento durante a carga.

- [ ] Confirmar que o Windows reconhece toda a RAM atribuída à máquina.
- [ ] Em VM, conferir limites, reserva, compartilhamento e eventual variação de memória no hipervisor.
- [ ] Somar o orçamento de todas as JVMs e demais aplicações da máquina.
- [ ] Reservar RAM para Windows, EDR/antivírus, agentes, cache e picos.
- [ ] Dimensionar o controlador também, principalmente ao receber resultados de vários injetores.

```text
Orçamento de uma JVM = heap máximo (-Xmx)
                    + metaspace e code cache
                    + pilhas de threads
                    + buffers diretos, TLS e outras alocações nativas
                    + estruturas internas do GC e margem para picos

RAM para a carga = soma dos orçamentos das JVMs + demais processos + reserva do Windows
```

`-Xmx` limita o heap, não o consumo total do processo. Monitorar o working set e os bytes privados junto com o heap. Muitos usuários virtuais também elevam o consumo de memória nativa, threads e conexões; não há uma relação universal entre threads e GB de RAM.

### Ponto de partida para uma JVM em servidor dedicado

| RAM do servidor | `-Xms` inicial | `-Xmx` inicial | Folga bruta fora do heap máximo |
| --- | --- | --- | --- |
| 8 GiB | `1g` | `3g` | 5 GiB |
| 16 GiB | `2g` | `6g` | 10 GiB |
| 32 GiB | `4g` | `12g` | 20 GiB |
| 64 GiB | `8g` | `24g` | 40 GiB |

A folga também acomoda a memória nativa da JVM. Reduzir os valores se houver outros serviços ou pouca RAM disponível. Esses exemplos não são recomendações oficiais de sizing. Aumentar o heap somente após medir pressão de heap e verificar margem no servidor.

Exigir `Xms <= Xmx`. Depois do piloto, avaliar `Xms = Xmx` se houver capacidade e benefício medido; essa configuração não é obrigatória e não elimina pausas de GC.

## 5. Pagefile e limite de memória comprometida

- [ ] Registrar se o pagefile é gerenciado pelo sistema ou possui tamanho definido pela operação.
- [ ] Conferir memória comprometida atual e pico em relação ao limite de commit.
- [ ] Garantir espaço livre no volume do pagefile e compatibilidade com a política de crash dumps.
- [ ] Não desativar o pagefile como pré-requisito do JMeter.
- [ ] Não usar pagefile para justificar heap maior que a RAM necessária ao conjunto de trabalho da carga.

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object AutomaticManagedPagefile
Get-CimInstance Win32_PageFileSetting |
    Select-Object Name, InitialSize, MaximumSize
Get-CimInstance Win32_PageFileUsage |
    Select-Object Name, AllocatedBaseSize, CurrentUsage, PeakUsage

$commit = Get-CimInstance Win32_PerfFormattedData_PerfOS_Memory
[pscustomobject]@{
    Available_MiB = $commit.AvailableMBytes
    Committed_GiB = [math]::Round($commit.CommittedBytes / 1GB, 2)
    CommitLimit_GiB = [math]::Round($commit.CommitLimit / 1GB, 2)
    CommitUsed_Pct = if ($commit.CommitLimit -gt 0) {
        [math]::Round(100.0 * $commit.CommittedBytes / $commit.CommitLimit, 1)
    } else { $null }
}
```

Os tamanhos das classes `Win32_PageFileSetting` e `Win32_PageFileUsage` são reportados em MB. Em uma configuração automática, a ausência de entradas em `Win32_PageFileSetting` não comprova ausência de pagefile; cruzar as consultas. Se os contadores CIM estiverem indisponíveis, usar o Gerenciador de Tarefas/Monitor de Desempenho e investigar a coleta.

O limite de commit depende da RAM e dos pagefiles. Aproximar-se dele pode impedir novas alocações mesmo sem o heap ter alcançado `-Xmx`. Manter o gerenciamento automático como ponto de partida quando compatível com a política do servidor; dimensionar ajustes pelo pico medido e pelos requisitos de dump, sem aplicar uma regra fixa de múltiplos da RAM. Consulte o [guia Microsoft de dimensionamento do pagefile](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/how-to-determine-the-appropriate-page-file-size-for-64-bit-versions-of-windows).

## 6. Heap e GC em setenv.bat

- [ ] Centralizar as opções locais em `C:\PERFORMANCE\tools\apache-jmeter\bin\setenv.bat`, preservando o conteúdo existente antes de editar.
- [ ] Usar `jmeter.bat`, que carrega esse arquivo; verificar outros wrappers antes de presumir o mesmo comportamento.
- [ ] Conferir `JMETER_COMPLETE_ARGS`, pois ele pode fazer o lançador ignorar `HEAP` e `GC_ALGO`.
- [ ] Evitar `-Xms`/`-Xmx` duplicados em `JVM_ARGS` ou nas variáveis globais do Java.

Exemplo de **conteúdo batch**, para um servidor de **16 GiB**, usando HotSpot/OpenJDK 25:

```bat
@echo off
rem Arquivo: C:\PERFORMANCE\tools\apache-jmeter\bin\setenv.bat
set "JAVA_HOME=C:\PERFORMANCE\tools\jdk-25"
set "PATH=%JAVA_HOME%\bin;%PATH%"
set "JM_LAUNCH=%JAVA_HOME%\bin\java.exe"
set "JM_START="
set "HEAP=-Xms2g -Xmx6g"
set "GC_ALGO=-XX:+UseG1GC"
set "JVM_ARGS=-Djava.awt.headless=true -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20M"
```

Salvar como `.bat`, sem BOM, preferencialmente com CRLF; o exemplo usa apenas caracteres ASCII. As aspas no padrão `set "NOME=valor"` evitam espaços acidentais no fim do valor.

O log de GC será relativo ao diretório de trabalho. Iniciar cada execução em uma pasta exclusiva em `results` para separar os arquivos e evitar conflitos. O exemplo redefine `JVM_ARGS`; incorporar outras opções já homologadas quando necessárias, sem duplicar flags. O uso dessas variáveis é documentado em [Running JMeter](https://jmeter.apache.org/usermanual/get-started.html#running).

O `PATH` e `JM_LAUNCH` acima fixam tanto a consulta de versão quanto o executável usado. `JM_START` vazio mantém a execução síncrona. Por exemplo, o [lançador batch do JMeter 5.6.3](https://raw.githubusercontent.com/apache/jmeter/rel/v5.6.3/bin/jmeter.bat) consulta `java` pelo `PATH`, usa `JM_LAUNCH` para iniciar a JVM e pode executar `pause` ao encontrar erros; apenas definir `JAVA_HOME` não cobre esses comportamentos.

- [ ] Começar com G1 e poucas opções; não copiar ajustes de CMS/PermGen ou flags removidas.
- [ ] Não fixar a geração jovem com `-Xmn`, `NewSize` ou `MaxNewSize` como ajuste padrão do G1.
- [ ] Conferir eventual limite `MaxMetaspaceSize` se houver muitos plugins; `-Xmx` não resolve falta de metaspace.
- [ ] Não reduzir `-Xss` sem validar os scripts e samplers quanto a estouro de pilha.
- [ ] Conferir logs de inicialização e opções efetivas no processo real.

Consulte o [guia do G1 no JDK 25](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html) e a [referência do comando java](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html).

## 7. Monitoramento do processo e do servidor

Durante o piloto, identificar a JVM correta; não selecionar apenas o primeiro `java.exe`:

```powershell
& "$env:JAVA_HOME\bin\jcmd.exe" -l
Get-CimInstance Win32_Process -Filter "Name = 'java.exe'" |
    Select-Object ProcessId, ExecutablePath, CommandLine

# Substituir pelo PID correto. Nao usar $PID, que identifica o PowerShell atual.
$jmeterProcessId = 12345
& "$env:JAVA_HOME\bin\jcmd.exe" $jmeterProcessId VM.flags
& "$env:JAVA_HOME\bin\jcmd.exe" $jmeterProcessId GC.heap_info
Get-Process -Id $jmeterProcessId | Select-Object Id, ProcessName,
    @{Name='WorkingSet_GiB'; Expression={[math]::Round($_.WorkingSet64 / 1GB, 2)}},
    @{Name='PrivateBytes_GiB'; Expression={[math]::Round($_.PrivateMemorySize64 / 1GB, 2)}},
    @{Name='Threads'; Expression={$_.Threads.Count}}, Handles
```

Executar `jcmd` sob a mesma conta do processo ou com acesso apropriado. Working set representa memória residente e pode incluir páginas compartilhadas; bytes privados ajudam a acompanhar alocações privadas. Nenhuma dessas medidas corresponde apenas ao heap.

- [ ] Coletar CPU total e por núcleo, memória disponível/commit, working set, bytes privados, threads e handles.
- [ ] Medir pausas/frequência de GC, disco, rede, conexões e taxa efetivamente gerada.
- [ ] Investigar crescimento contínuo de memória, handles ou threads ao longo do teste.
- [ ] Correlacionar paginação com RAM disponível e I/O; page faults isolados não demonstram acesso ao pagefile.
- [ ] Configurar retenção de métricas e logs suficiente para comparar execuções.

No Monitor de Desempenho (`perfmon.exe`), acompanhar as famílias Processor, Memory, Process, PhysicalDisk e Network Interface. Os nomes de contadores são localizados; com PowerShell, consultar `Get-Counter -ListSet *` antes de reutilizar nomes em inglês. Consulte a [documentação do Get-Counter](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-counter?view=powershell-5.1).

## 8. Disco, energia, rede e horário

- [ ] Reservar espaço para JTL, logs de GC, temporários, relatório HTML e crescimento do pagefile.
- [ ] Estimar volume de JTL: amostras/s × duração × tamanho médio por linha, com margem.
- [ ] Validar diretórios temporários da conta e permissões; se usar `C:\PERFORMANCE\temp`, configurar `TEMP`/`TMP` no script que inicia o processo e conferir o comportamento da JVM.
- [ ] Registrar o plano de energia ativo e avaliar desempenho consistente no piloto, inclusive no hipervisor.
- [ ] Agendar backups, varreduras e rotinas pesadas fora da medição quando possível.
- [ ] Medir eventual impacto do EDR/antivírus; tratar exceções específicas conforme a política da operação se houver evidência de interferência.
- [ ] Validar DNS, proxy, rota, portas do alvo e limites de conexões/NAT.
- [ ] Configurar timeouts de conexão/resposta e avaliar keep-alive no plano.
- [ ] Conferir sincronização de relógio e fuso entre gerador, alvo e monitoramento.

```powershell
Get-Volume -DriveLetter C | Select-Object DriveLetter, FileSystem,
    Size, SizeRemaining, HealthStatus
powercfg /getactivescheme
Get-Date -Format o
Get-TimeZone
w32tm /query /status
Get-NetFirewallProfile | Select-Object Name, Enabled
netsh int ipv4 show dynamicport tcp
netsh int ipv6 show dynamicport tcp

# Substituir pelo host e porta reais do teste.
Resolve-DnsName 'api.exemplo.local'
Test-NetConnection -ComputerName 'api.exemplo.local' -Port 443
```

Durante a carga, se necessário, consultar a distribuição de estados TCP da JVM identificada:

```powershell
Get-NetTCPConnection -OwningProcess $jmeterProcessId -ErrorAction SilentlyContinue |
    Group-Object State | Select-Object Name, Count
```

Nem todas as conexões em `TIME_WAIT` permanecem atribuídas ao PID; complementar com a visão do host. A enumeração também tem custo em cenários com muitas conexões. Não alterar faixa de portas efêmeras, `TcpTimedWaitDelay`, autotuning ou IPv6 sem diagnóstico e comparação antes/depois. Consulte o [guia Microsoft sobre esgotamento de portas](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/tcp-ip-port-exhaustion-troubleshooting?source=recommendations).

## 9. Execução pelo Agendador ou como serviço

- [ ] Para execução agendada, usar uma conta com acesso aos arquivos, rede e certificados necessários.
- [ ] Configurar o diretório inicial como `C:\PERFORMANCE\scripts` e usar caminhos absolutos no script.
- [ ] Definir `JAVA_HOME`, `JMETER_HOME` e ambiente no script; não depender da sessão RDP.
- [ ] Validar a tarefa com a conta sem sessão interativa aberta, conforme a modalidade de logon configurada.
- [ ] Impedir sobreposição de execuções e conferir limites de duração, condições de execução e política de reinício.
- [ ] Registrar saída, código de término e resultados de cada execução.
- [ ] Validar permissões de logon para tarefa/serviço e políticas de execução de scripts aplicáveis.

Se salvar o exemplo da seção 11 em `C:\PERFORMANCE\scripts\run-jmeter.ps1`, configurar a tarefa com:

| Campo do Agendador | Exemplo |
| --- | --- |
| Programa/script | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| Argumentos | `-NoProfile -NonInteractive -File C:\PERFORMANCE\scripts\run-jmeter.ps1` |
| Iniciar em | `C:\PERFORMANCE\scripts` |

`jmeter.bat` e `jmeter-server.bat` não são serviços nativos do Windows. Se precisar manter um injetor remoto como serviço, usar um wrapper apropriado e homologado, com conta, diretório de trabalho, ambiente, logs e encerramento definidos. Conferir se ele chama `jmeter.bat` e carrega `setenv.bat`; um wrapper que inicia `java.exe` diretamente precisa receber suas próprias opções de JVM.

Não aplicar `ulimit` ou configurações de systemd ao Windows. Se houver limites impostos pelo wrapper ou por Job Objects, verificar o limite efetivo de memória/processos e o comportamento ao alcançá-lo.

## 10. Plano de teste e injetores remotos

- [ ] Definir alvo, duração, ramp-up, concorrência/taxa, massa de dados e critérios de interrupção.
- [ ] Validar autenticação, tokens, correlações, assertions e conteúdo das respostas.
- [ ] Executar carga em CLI com `-n`; usar GUI para criação e diagnóstico do plano.
- [ ] Desabilitar listeners visuais, especialmente View Results Tree, durante a carga.
- [ ] Preferir JTL CSV, salvar apenas os campos necessários e evitar corpos de resposta na medição.
- [ ] Parametrizar o plano para um piloto pequeno e validar todos os scripts no Java 25.

Essas práticas de execução e redução de consumo constam nas [boas práticas do JMeter](https://jmeter.apache.org/usermanual/best-practices.html#lean_mean).

Se este Windows Server controlar ou executar testes distribuídos:

- [ ] Padronizar versões do JDK/JMeter, plugins, drivers e propriedades entre os nós.
- [ ] Copiar CSVs, certificados e arquivos auxiliares para cada injetor, com caminhos válidos no sistema local.
- [ ] Validar RMI nos dois sentidos, IP/hostname anunciado e portas configuradas de registry, engine e retorno ao controlador.
- [ ] Criar regras de firewall específicas para origens/portas necessárias e conferir configuração TLS/certificados do RMI.
- [ ] Dimensionar o controlador para receber e gravar os resultados agregados.
- [ ] Calcular a carga total: 100 threads em quatro injetores normalmente representam 400 threads, pois cada nó executa o plano completo.

Consultar a documentação de [testes distribuídos do JMeter](https://jmeter.apache.org/usermanual/remote-test.html). As portas necessárias dependem das propriedades e não devem ser deduzidas apenas dos exemplos dos instaladores antigos.

## 11. Teste piloto e liberação da carga

Antes de executar, confirmar que o Thread Group usa `${__P(threads,1)}`, `${__P(rampup,1)}` e `${__P(duration,60)}`, incluindo agendamento/duração habilitados. Sem essa parametrização, `-Jthreads=1` e `-Jduration=60` não reduzem a carga configurada no JMX. Ajustar o caminho do plano e validar a massa de dados.

Exemplo PowerShell para salvar como `C:\PERFORMANCE\scripts\run-jmeter.ps1`:

```powershell
$ErrorActionPreference = 'Stop'
$env:JAVA_HOME = 'C:\PERFORMANCE\tools\jdk-25'
$env:JMETER_HOME = 'C:\PERFORMANCE\tools\apache-jmeter'
$env:Path = "$env:JAVA_HOME\bin;$env:JMETER_HOME\bin;$env:Path"
$env:JM_LAUNCH = "$env:JAVA_HOME\bin\java.exe"
$env:JM_START = $null
$env:TEMP = 'C:\PERFORMANCE\temp'
$env:TMP = $env:TEMP
$testPlan = 'C:\PERFORMANCE\plans\teste.jmx'
$resultsRoot = 'C:\PERFORMANCE\results'
$launcher = Join-Path $env:JMETER_HOME 'bin\jmeter.bat'

foreach ($requiredFile in @($testPlan, $launcher, "$env:JAVA_HOME\bin\java.exe")) {
    if (-not (Test-Path -LiteralPath $requiredFile -PathType Leaf)) {
        throw "Arquivo obrigatorio ausente: $requiredFile"
    }
}
New-Item -ItemType Directory -Path $env:TEMP -Force | Out-Null
New-Item -ItemType Directory -Path $resultsRoot -Force | Out-Null
$runName = 'run-{0}-{1}' -f (Get-Date -Format 'yyyyMMdd-HHmmss'),
    ([guid]::NewGuid().ToString('N').Substring(0, 8))
$runDirectory = Join-Path $resultsRoot $runName
New-Item -ItemType Directory -Path $runDirectory -ErrorAction Stop | Out-Null

$jmeterArguments = @(
    '-n', '-t', $testPlan,
    '-Jthreads=1', '-Jrampup=1', '-Jduration=60',
    '-l', (Join-Path $runDirectory 'results.jtl'),
    '-j', (Join-Path $runDirectory 'jmeter.log')
)

Push-Location -LiteralPath $runDirectory
try {
    # Fornecer uma linha e fechar stdin evita espera por teclado em um pause do batch.
    '' | & $launcher @jmeterArguments *> (Join-Path $runDirectory 'console.log')
    $jmeterExitCode = $LASTEXITCODE
    if ($jmeterExitCode -ne 0) {
        throw "JMeter terminou com codigo $jmeterExitCode. Consulte $runDirectory"
    }
} finally {
    Pop-Location
}
Write-Output "Resultados: $runDirectory"
```

O script cria uma pasta exclusiva e retorna erro quando o lançador informa um código diferente de zero. Wrappers e comandos batch podem afetar a propagação do código; conferir também a existência e integridade do JTL e os logs. O código de saída zero, isoladamente, não comprova sucesso funcional nem cumprimento de SLA: conferir assertions, erros e métricas no JTL.

- [ ] Confirmar ausência de flags inválidas, falhas de inicialização e incompatibilidades de plugins/scripts.
- [ ] Conferir `VM.flags` e heap efetivo da JVM em execução.
- [ ] Aumentar a carga gradualmente e acompanhar CPU, memória, commit, GC, disco e rede em cada etapa.
- [ ] Confirmar ausência de OOM, crescimento contínuo de memória e pressão sustentada de paginação.
- [ ] Confirmar que o gerador entrega a taxa desejada com folga e não limita a medição do alvo.
- [ ] Conferir sucesso funcional e registrar critérios de interrupção antes da carga oficial.
- [ ] Manter o monitoramento durante toda a execução, inclusive em testes longos.

Como sinais iniciais de investigação, observar CPU sustentada acima de 80%, commit próximo do limite e crescimento do heap após GC. Esses sinais não são limites oficiais de aprovação: definir os limites finais pelo comportamento medido do servidor e pelos objetivos do teste.

Gerar o relatório depois da medição, com recursos disponíveis. Informar o diretório real impresso pelo script:

```powershell
$env:JMETER_HOME = 'C:\PERFORMANCE\tools\apache-jmeter'
$completedRun = 'C:\PERFORMANCE\results\run-SUBSTITUIR'
& "$env:JMETER_HOME\bin\jmeter.bat" -g "$completedRun\results.jtl" -o "$completedRun\report"
```

O diretório `report` precisa estar vazio ou não existir. A geração também consome RAM e CPU; se o exemplo de `setenv.bat` estiver ativo, o log de GC será gravado no diretório de trabalho dessa chamada.

### Diagnóstico rápido de bloqueios

| Sintoma | Verificar primeiro |
| --- | --- |
| `Could not reserve enough space for object heap` | Arquitetura da JVM, tamanho de heap, espaço de endereço e capacidade de commit. |
| `OutOfMemoryError: Java heap space` | Heap, respostas grandes, objetos retidos e listeners; ampliar somente com RAM disponível. |
| `OutOfMemoryError: Metaspace` | Limite de metaspace, plugins e carregamento de classes; `-Xmx` não corrige esse limite. |
| `unable to create native thread` | Memória nativa/commit, número de threads e limites do wrapper/Job Object. |
| `Unrecognized VM option` | Flag removida ou incompatível com o JDK/fornecedor. |
| Falha JSR223 / `Unsupported class file major version` | Compatibilidade de Groovy/ASM e demais dependências com Java 25. |
| `BindException`, conexões falhando ou excesso de `TIME_WAIT` | Portas efêmeras, NAT, keep-alive, rede e destino. |
| Funciona no RDP, falha no Agendador | Conta, ambiente, diretório inicial, permissões e acesso aos dados/rede. |
| Throughput estaciona com CPU alta no gerador | Saturação do injetor, scripts, GC e necessidade de distribuir carga. |

Consultar `jmeter.log`, `console.log`, logs de GC e eventos Application/System do Windows no mesmo intervalo da execução. Se houver crash nativo, preservar também o arquivo `hs_err_pid*.log`, quando gerado.

**Liberar a carga oficial quando:** Java 25/JMeter/dependências tiverem passado pelo piloto, as opções efetivas estiverem conferidas, houver folga medida de recursos e estiverem definidos os critérios de sucesso e interrupção.
