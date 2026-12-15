# Checklist de ambiente Linux para Apache JMeter com Java 25

Este checklist prepara uma máquina física ou VM para executar o JMeter diretamente no Linux, sem contêiner. Abrange Ubuntu, Debian, RHEL, Rocky Linux e Alpine. Execute os diagnósticos com o mesmo usuário que executará o teste; use privilégios administrativos apenas nas configurações do sistema.

**Ajustar a memória significa dimensionar o heap da JVM e garantir RAM suficiente para o processo completo.** Aumentar `-Xmx` não adiciona RAM à máquina. Em uma VM, uma ampliação de RAM precisa ser feita no hipervisor ou provedor e confirmada pelo sistema operacional.

Os valores deste documento são exemplos para um teste piloto. A quantidade de usuários suportada depende dos samplers, scripts, respostas, conexões e recursos do gerador; não há uma relação universal entre threads e GB de RAM.

## 1. Identificação e compatibilidade

- [ ] Registrar distribuição, versão, kernel, arquitetura, vCPUs, RAM e finalidade da máquina: injetor, controlador ou ambos.
- [ ] Instalar um JDK 25 de 64 bits, com atualização de segurança vigente e suporte do fornecedor à distribuição e arquitetura escolhidas.
- [ ] Registrar versão e fornecedor do JDK, versão do JMeter e versões dos plugins e drivers.
- [ ] Verificar as notas da versão específica do JMeter antes de adotar Java 25.
- [ ] Executar todos os componentes usados pelo plano em um teste pequeno no Java 25: JSR223/Groovy, plugins, JDBC, JMS e bibliotecas próprias.
- [ ] Confirmar que scripts, serviço e terminal usam o mesmo JDK.

```sh
cat /etc/os-release
uname -r
uname -m
getconf _NPROCESSORS_ONLN
command -v java
java -version
```

O requisito mínimo de Java do JMeter não comprova que todos os plugins e bibliotecas funcionarão no Java 25. As notas do JMeter 5.6.3 indicam Java 8 ou superior, com Java 17 ou superior recomendado, mas isso não representa uma homologação completa deste ambiente no Java 25. Consulte as [notas de versão do JMeter](https://jmeter.apache.org/changes.html).

Para scripts Groovy, verificar a versão embarcada e o suporte correspondente ao JDK. Por exemplo, o Groovy 5 documenta compatibilidade com JDK 11–25; isso não implica que seja seguro substituir isoladamente os JARs do JMeter por Groovy 5. Use uma combinação suportada e valide o plano real. Consulte as [notas do Groovy 5](https://groovy-lang.org/releasenotes/groovy-5.0.html).

**Contexto deste repositório:** os instaladores Linux existentes usam Java 11/17, configuram até `-Xmx25G` e contêm alterações como desativação de swap e SELinux. Revisar essas decisões antes de reutilizá-los. Este checklist não altera os instaladores nem homologa suas configurações para Java 25.

## 2. Diferenças entre distribuições

O cálculo de heap é o mesmo nas distribuições. Mudam os pacotes, os caminhos do JDK, a biblioteca C e o gerenciamento do serviço.

| Família | Consulta de disponibilidade do JDK 25 | Serviço e particularidades |
| --- | --- | --- |
| Ubuntu / Debian | `apt-cache search openjdk-25` e `apt-cache policy openjdk-25-jdk` | Geralmente systemd; `update-alternatives` administra o Java padrão. |
| RHEL / Rocky Linux | `dnf list --available '*openjdk*25*'` | Geralmente systemd; `alternatives` administra o Java padrão. Verificar repositórios habilitados, assinatura dos RPMs e política de suporte. |
| Alpine | `apk search -x 'openjdk25*'` | Geralmente OpenRC em uma instalação completa; usa musl. Verificar a versão/branch e a arquitetura do repositório. |

- [ ] Atualizar os metadados do gerenciador de pacotes antes da consulta, conforme a rotina da máquina.
- [ ] Se o pacote não existir nos repositórios aprovados, selecionar uma distribuição de JDK 25 do fornecedor que suporte o sistema; conferir assinatura/checksum e requisitos de libc.
- [ ] No Alpine, usar JDK compilado para musl. Um arquivo Linux destinado à glibc não deve ser presumido compatível.
- [ ] Não misturar repositórios Alpine estáveis e `edge` apenas para obter o JDK. Escolher uma versão do sistema ou fornecedor compatível.
- [ ] Instalar certificados CA, dados de fuso horário e ferramentas de diagnóstico necessárias.

O [catálogo de pacotes do Alpine](https://pkgs.alpinelinux.org/package/edge/community/x86_64/openjdk25-jdk) mostra um JDK 25 dependente de musl; a existência nessa branch não garante disponibilidade na sua instalação.

Ferramentas úteis, se disponíveis nos repositórios da distribuição:

| Família | Pacotes de diagnóstico |
| --- | --- |
| Ubuntu / Debian | `procps`, `sysstat`, `iproute2`, `curl`, `ca-certificates`, `tzdata` |
| RHEL / Rocky Linux | `procps-ng`, `sysstat`, `iproute`, `curl`, `ca-certificates`, `tzdata` |
| Alpine | `procps`, `sysstat`, `iproute2`, `curl`, `ca-certificates`, `tzdata` |

No Alpine, as versões BusyBox de alguns comandos têm menos opções. Os exemplos com `free -h`, `vmstat` e `ps` pressupõem as ferramentas compatíveis instaladas.

## 3. Caminhos, usuário e arquivos

Definir caminhos reais. Os caminhos abaixo são exemplos; `/opt/jdk-25` pode ser um link administrado para a instalação homologada.

```sh
export JAVA_HOME=/opt/jdk-25
export JMETER_HOME=/opt/apache-jmeter
export PATH="$JAVA_HOME/bin:$JMETER_HOME/bin:$PATH"

test -x "$JAVA_HOME/bin/java"
test -x "$JMETER_HOME/bin/jmeter"
"$JAVA_HOME/bin/java" -version
"$JAVA_HOME/bin/javac" -version
"$JMETER_HOME/bin/jmeter" -v
```

- [ ] Confirmar Java **25** nas saídas e JVM de **64 bits**, por exemplo com `java -XshowSettings:properties -version`.
- [ ] Conferir variáveis herdadas: `JRE_HOME`, `HEAP`, `GC_ALGO`, `JVM_ARGS`, `JMETER_OPTS`, `JMETER_COMPLETE_ARGS`, `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS` e `_JAVA_OPTIONS`. Não divulgar valores que contenham credenciais.
- [ ] Executar o JMeter com usuário dedicado sem privilégios administrativos.
- [ ] Garantir leitura do JMX, CSVs, certificados e scripts; garantir escrita nos diretórios de resultados, logs e temporários.
- [ ] Usar scripts com fim de linha LF e permissões de execução adequadas ao Linux.
- [ ] Conferir integridade do pacote JMeter obtido de fonte oficial e fixar as versões utilizadas.
- [ ] No serviço, definir variáveis explicitamente: systemd/OpenRC não devem depender do perfil de um terminal interativo.

## 4. RAM disponível e orçamento de memória

```sh
free -h
awk '/MemTotal:|MemAvailable:|SwapTotal:|SwapFree:/ {print}' /proc/meminfo
df -h /tmp
vmstat 1 10
```

- [ ] Usar `MemAvailable` para avaliar a folga do host; memória em cache pode ser reaproveitável.
- [ ] Considerar outros processos e o pico esperado durante todo o teste.
- [ ] Se houver serviço systemd, verificar `MemoryHigh`, `MemoryMax`, limites herdados da slice e política de OOM.
- [ ] Orçar cada JVM separadamente se houver mais de uma instância na máquina.
- [ ] Reservar memória para sistema operacional, agentes de monitoramento, cache de arquivos e geração posterior de relatórios.

```text
Orçamento da JVM = heap máximo (-Xmx)
                 + metaspace e code cache
                 + pilhas de threads
                 + buffers diretos, TLS e outras alocações nativas
                 + estruturas internas do GC e margem para picos

Soma dos orçamentos das JVMs + demais processos + reserva do SO < RAM utilizável
```

O processo pode ser encerrado por falta de memória mesmo com heap abaixo de `-Xmx`. Medir RSS e o consumo do serviço, além do heap. Pilhas também consomem memória: 2.000 threads com `-Xss1m` representam aproximadamente 2 GiB de espaço reservado para pilhas, sem incluir o restante do processo; reserva de endereço não é igual a RAM residente.

### Ponto de partida para uma JVM em um injetor dedicado

| RAM da máquina | `-Xms` inicial | `-Xmx` inicial | Folga bruta fora do heap máximo |
| --- | --- | --- | --- |
| 4 GiB | `512m` | `1g` | 3 GiB |
| 8 GiB | `1g` | `3g` | 5 GiB |
| 16 GiB | `2g` | `6g` | 10 GiB |
| 32 GiB | `4g` | `12g` | 20 GiB |
| 64 GiB | `8g` | `24g` | 40 GiB |

Estes valores são sugestões conservadoras para iniciar medições, não requisitos oficiais nem garantia de capacidade. A folga da tabela também precisa acomodar a memória nativa da JVM. Reduzir o heap se houver outros serviços ou um limite de serviço menor. Aumentar somente com evidência de pressão de heap e RAM disponível.

`-Xms` define o heap inicial e `-Xmx` o máximo; exigir `Xms <= Xmx`. Após o piloto, pode-se avaliar `Xms = Xmx` para reduzir variações de expansão, desde que a máquina comporte a configuração. Não é obrigatório, e não elimina pausas de GC.

## 5. Configuração de memória do JMeter

- [ ] Centralizar a configuração em `$JMETER_HOME/bin/setenv.sh`, preservando configurações existentes antes de editar.
- [ ] Usar o lançador `bin/jmeter`, que carrega `setenv.sh`; não presumir o mesmo comportamento ao chamar `java -jar` ou outro wrapper.
- [ ] Remover conflitos de `-Xms`/`-Xmx` inseridos por scripts antigos em `JVM_ARGS` ou nas variáveis globais do Java.
- [ ] Verificar se `JMETER_COMPLETE_ARGS` está definido: ele pode fazer o lançador ignorar `HEAP` e `GC_ALGO`.

Exemplo de conteúdo de `setenv.sh` para a máquina de **16 GiB** da tabela, usando HotSpot/OpenJDK 25:

```sh
# Arquivo: $JMETER_HOME/bin/setenv.sh — sintaxe POSIX sh, salvar com LF.
export JAVA_HOME=/opt/jdk-25
export HEAP="-Xms2g -Xmx6g"
export GC_ALGO="-XX:+UseG1GC"
export JVM_ARGS="-Djava.awt.headless=true -Xlog:gc*:file=gc-%p-%t.log:time,uptime,level,tags:filecount=5,filesize=20M"
```

Os logs de GC serão criados no diretório de trabalho; ele deve existir, permitir escrita e ter espaço. Cada execução deve usar um diretório próprio. O exemplo define integralmente `JVM_ARGS`; incorporar ali outras opções necessárias já homologadas, evitando duplicatas.

O manual documenta `HEAP`, `JVM_ARGS`, `GC_ALGO` e o carregamento de `setenv.sh` pelo script Unix. Consulte a seção [Running JMeter](https://jmeter.apache.org/usermanual/get-started.html#running).

- [ ] Não copiar opções antigas como PermGen, CMS ou flags removidas sem verificar o JDK 25.
- [ ] Começar com G1 e poucas opções; não fixar a geração jovem com `-Xmn`, `NewSize` ou `MaxNewSize` como ajuste padrão.
- [ ] Se existir `MaxMetaspaceSize`, confirmar que o limite comporta os plugins; aumentar `-Xmx` não resolve falta de metaspace.
- [ ] Não reduzir `-Xss` sem validar scripts e samplers quanto a `StackOverflowError`.
- [ ] Validar as opções no Java 25 antes de iniciar carga; um coletor diferente de HotSpot pode aceitar opções distintas.

A recomendação de começar com G1 sem ajustes extensos e evitar limitar a geração jovem consta no [guia de ajuste do G1 no JDK 25](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html).

Durante o piloto, identificar o PID da JVM do JMeter e verificar as opções efetivas:

```sh
"$JAVA_HOME/bin/jcmd" -l
# Substituir 12345 pelo PID correto; executar como o usuário do processo.
"$JAVA_HOME/bin/jcmd" 12345 VM.flags
"$JAVA_HOME/bin/jcmd" 12345 GC.heap_info
ps -p 12345 -o pid,nlwp,rss,vsz,%cpu,%mem,args
```

`jcmd` exige condições de acesso/attach adequadas. `RSS` e `VSZ` do `ps` normalmente são mostrados em KiB. Caso necessário, habilitar `-XX:NativeMemoryTracking=summary` antes de iniciar um piloto de diagnóstico e consultar `jcmd 12345 VM.native_memory summary`; avaliar o custo adicional antes de mantê-lo na medição oficial. Consulte as [ferramentas de diagnóstico do JDK 25](https://docs.oracle.com/en/java/javase/25/troubleshoot/diagnostic-tools.html).

## 6. Swap e parâmetros de memória do Linux

- [ ] Registrar swap existente, `vm.swappiness` e comportamento de paginação no piloto.
- [ ] Investigar atividade sustentada de swap nas colunas `si`/`so` do `vmstat`, desconsiderando a primeira linha, que representa médias desde o boot.
- [ ] Não usar swap para compensar heap maior que a capacidade da máquina.
- [ ] Não executar `swapoff -a` como pré-requisito automático: é necessário acomodar em RAM as páginas que estavam na swap.
- [ ] Não alterar `overcommit_memory`, THP, huge pages ou limpar caches como configuração obrigatória do JMeter. Qualquer experimento deve ser medido e registrado.

```sh
cat /proc/swaps
sysctl vm.swappiness vm.overcommit_memory
vmstat 1 10
```

Se o piloto justificar experimentar menor preferência por swap em disco, primeiro registrar o valor atual e testar uma alteração temporária:

```sh
sysctl -n vm.swappiness
# Exemplo opcional; registrar o valor anterior para restauração.
sudo sysctl -w vm.swappiness=10
```

Persistir em `/etc/sysctl.d/90-jmeter.conf` somente após validar o efeito e confirmar que o mecanismo de boot da distribuição carrega esse diretório. No Alpine, verificar a configuração do serviço `sysctl` do OpenRC. O valor `10` é um experimento, não uma recomendação universal; zram/zswap mudam o custo relativo da troca. `swappiness=0` também não equivale a desativar swap. Consulte a [documentação de memória virtual do kernel](https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html).

## 7. Limites de arquivos, threads e serviços

- [ ] Conferir limites de descritores, processos/threads e memória virtual na sessão efetiva.
- [ ] Dimensionar descritores para conexões simultâneas, arquivos de dados, logs e margem.
- [ ] Conferir tarefas/threads permitidas no serviço, incluindo threads internas de GC e bibliotecas.
- [ ] Verificar os limites no processo em execução, não apenas no terminal de administração.

```sh
ulimit -Sn
ulimit -Hn
ulimit -a
# Durante o piloto, substituir pelo PID correto.
cat /proc/12345/limits
```

### Ubuntu, Debian, RHEL e Rocky com systemd

Para um serviço existente chamado `jmeter-server.service`:

```sh
systemctl cat jmeter-server.service
systemctl show jmeter-server.service \
  -p User -p MainPID -p LimitNOFILE -p TasksMax \
  -p MemoryHigh -p MemoryMax -p ControlGroup
```

Exemplo de drop-in, editado com `sudo systemctl edit jmeter-server.service`, para um injetor de 16 GiB com heap máximo de 6 GiB:

```ini
[Service]
Environment="JAVA_HOME=/opt/jdk-25"
Environment="JMETER_HOME=/opt/apache-jmeter"
LimitNOFILE=65536
TasksMax=8192
MemoryMax=12G
```

Os números são exemplos: `MemoryMax` limita o consumo total contabilizado pelo serviço, e `TasksMax` inclui threads. Confirmar compatibilidade com a versão local do systemd, limites herdados e capacidade do host. Avaliar `MemoryHigh` já existente, que pode induzir pressão de memória antes do teto. Consulte os manuais [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) e [systemd.resource-control](https://www.freedesktop.org/software/systemd/man/251/systemd.resource-control.html).

Após editar, recarregar a configuração e reiniciar o serviço em uma janela sem teste ativo. Conferir novamente as propriedades e o PID. Ajustar o nome da unidade se ela for diferente. Esse drop-in não cria um serviço nem substitui seu `ExecStart`.

### Terminal e Alpine com OpenRC

Uma sessão pode aumentar o limite soft até o hard existente:

```sh
# Exemplo; só funciona se o limite hard permitir.
ulimit -n 65536
```

Para persistência, em sessões PAM verificar `/etc/security/limits.d/` e o carregamento de `pam_limits`. Serviços systemd usam limites próprios. No Alpine sem PAM, configurar os limites no wrapper ou no serviço OpenRC que inicia o JMeter; conferir o resultado em `/proc/<PID>/limits`. Não presumir que criar `limits.conf` seja suficiente.

## 8. CPU, disco, rede e horário

- [ ] Reservar CPU para o gerador e observar saturação por núcleo, frequência e, em VMs, CPU steal.
- [ ] Verificar espaço e inodes para JTL, logs, arquivos temporários e relatório HTML.
- [ ] Estimar o volume do JTL a partir do piloto: amostras/s × duração × bytes médios por linha, com margem.
- [ ] Evitar que a escrita dos resultados ou o envio ao monitoramento limite a taxa gerada.
- [ ] Validar DNS, rotas, proxy, latência de base, portas e limites de conexões/NAT até os alvos.
- [ ] Configurar timeouts de conexão e resposta no plano para evitar threads presas indefinidamente.
- [ ] Conferir relógio sincronizado e fuso consistente entre gerador, alvo e monitoramento.
- [ ] No RHEL/Rocky, investigar negações SELinux e ajustar permissões/políticas necessárias; manter os controles de acesso do ambiente.

```sh
df -h
df -i
date -Is
ip route
ss -s
sysctl net.ipv4.ip_local_port_range
mpstat -P ALL 1 5
iostat -xz 1 5
```

Verificar sincronismo com `timedatectl` e/ou `chronyc tracking`, conforme os serviços instalados; no Alpine pode haver outro cliente NTP. Não desativar IPv6 nem alterar parâmetros TCP sem um problema identificado. Esgotamento de portas efêmeras e NAT exige avaliar conexões, keep-alive e distribuição de carga.

## 9. Plano de teste e execução distribuída

- [ ] Definir alvo, duração, ramp-up, concorrência/taxa, massa de dados e critérios de interrupção.
- [ ] Validar correlações, autenticação, expiração de tokens, assertions e sucesso funcional.
- [ ] Desabilitar listeners visuais como View Results Tree durante carga.
- [ ] Preferir JTL CSV, salvar apenas campos necessários e evitar armazenar corpos de resposta na carga.
- [ ] Em JSR223, avaliar Groovy com cache de compilação; validar as dependências no Java 25.
- [ ] Parametrizar o plano para permitir um piloto realmente pequeno.

Executar carga em modo CLI e reduzir listeners e dados gravados são recomendações das [boas práticas do JMeter](https://jmeter.apache.org/usermanual/best-practices.html#lean_mean).

Se houver vários injetores executando diretamente em máquinas Linux:

- [ ] Padronizar JDK, JMeter, plugins, drivers e propriedades em todos os nós.
- [ ] Copiar previamente CSVs, certificados e arquivos auxiliares para cada nó, com caminhos válidos.
- [ ] Validar conectividade RMI nos dois sentidos, portas configuradas e hostname/IP anunciado.
- [ ] Verificar certificados e configuração TLS do RMI.
- [ ] Dimensionar heap e recursos de cada injetor e do controlador separadamente.
- [ ] Calcular a concorrência total: cada injetor executa o plano completo; 100 threads em quatro injetores normalmente significam 400 threads.

Consulte a documentação de [testes distribuídos do JMeter](https://jmeter.apache.org/usermanual/remote-test.html).

## 10. Teste piloto e liberação da carga

O comando abaixo pressupõe que o JMX foi parametrizado com `${__P(threads,1)}`, `${__P(rampup,1)}` e `${__P(duration,60)}`, incluindo agendamento/duração no Thread Group. Caso contrário, esses parâmetros não reduzem a carga. Conferir o plano antes de executar.

```sh
# Definir os caminhos reais antes de executar.
TEST_PLAN=/srv/jmeter/plans/teste.jmx
RESULTS_ROOT=/srv/jmeter/results

# Diretório exclusivo para evitar mistura de resultados de execuções.
mkdir -p "$RESULTS_ROOT"
RUN_DIR=$(mktemp -d "$RESULTS_ROOT/run-XXXXXXXX") || exit 1
cd "$RUN_DIR" || exit 1

"$JMETER_HOME/bin/jmeter" -n \
  -t "$TEST_PLAN" \
  -Jthreads=1 -Jrampup=1 -Jduration=60 \
  -l "$RUN_DIR/results.jtl" \
  -j "$RUN_DIR/jmeter.log"
```

Validar resultados e logs antes de aumentar a carga em etapas. O código de saída do JMeter, isoladamente, não comprova ausência de falhas funcionais ou cumprimento de SLA.

- [ ] Confirmar ausência de erros de inicialização, flags inválidas e falhas de plugins/scripts.
- [ ] Verificar heap efetivo, RSS, threads, CPU, GC, I/O e rede durante o piloto e durante o aumento gradual de carga.
- [ ] Confirmar ausência de OOM, crescimento persistente de memória e paginação sustentada.
- [ ] Confirmar que o injetor entrega a taxa pretendida com folga e não limita a medição do alvo.
- [ ] Conferir amostras, erros e assertions no JTL; falhas funcionais também bloqueiam a liberação.
- [ ] Registrar limites de interrupção apropriados ao ambiente antes da carga oficial.
- [ ] Manter monitoramento durante toda a execução, inclusive em testes longos.

Como ponto de partida operacional, investigar CPU sustentada acima de 80%, crescimento contínuo do heap após GC ou consumo total próximo do limite do serviço. Esses sinais não são limites oficiais; definir os limites finais com o comportamento medido do gerador e os objetivos do teste.

Gerar o relatório após a medição, com capacidade disponível. No mesmo shell do exemplo anterior:

```sh
"$JMETER_HOME/bin/jmeter" -g "$RUN_DIR/results.jtl" -o "$RUN_DIR/report"
```

O diretório do relatório precisa estar vazio ou não existir. A geração também consome memória e CPU.

### Diagnóstico rápido de bloqueios

| Sintoma | O que verificar primeiro |
| --- | --- |
| `OutOfMemoryError: Java heap space` | Heap, respostas grandes, objetos retidos, listeners e volume de dados. Aumentar heap somente com RAM disponível. |
| `OutOfMemoryError: Metaspace` | Limite de metaspace, plugins e carregamento de classes; `-Xmx` não corrige esse limite. |
| `unable to create native thread` | Threads, memória nativa, limites do usuário e `TasksMax`. |
| Processo terminado com `Killed` / sinal 9 | Logs do kernel, OOM do serviço/host e outras causas de SIGKILL; o texto sozinho não prova OOM. |
| `Too many open files` | Limite efetivo de descritores e conexões/arquivos abertos. |
| `Unrecognized VM option` | Flag antiga ou incompatível com o JDK/fornecedor selecionado. |
| `Unsupported class file major version` ou falhas JSR223 | Compatibilidade de Groovy, ASM, plugins e bibliotecas com Java 25. |
| Throughput estaciona com CPU alta no gerador | Capacidade do injetor, scripts, GC e necessidade de distribuir a carga. |

Em máquinas systemd, consultar `journalctl -k` e `journalctl -u jmeter-server.service` quando aplicável. No Alpine, usar os logs do kernel e do serviço disponíveis na instalação. Comparar horários para associar o evento à execução correta.

**Liberar a carga oficial quando:** a combinação Java 25/JMeter/dependências tiver passado pelo piloto, as configurações efetivas estiverem conferidas, houver folga medida nos recursos do gerador e estiverem definidos os critérios de interrupção e sucesso.

Referência adicional para as opções HotSpot usadas nos exemplos: [comando `java` do JDK 25](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html).
