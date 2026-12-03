# Guia de Assistência Técnica — Diagnóstico de Notebook

## 1. Objetivo do atendimento

O objetivo da primeira avaliação é identificar a causa da lentidão do notebook antes de recomendar qualquer intervenção.

Não se deve recomendar formatação ou upgrade sem antes realizar um diagnóstico.

As principais causas de lentidão podem ser:

- Memória RAM insuficiente.
- HD tradicional com baixo desempenho.
- SSD com problemas ou pouco espaço disponível.
- Excesso de programas na inicialização.
- Processos consumindo muitos recursos.
- Problemas no Windows.
- Superaquecimento.
- Limitações do processador.

---

## 2. Entendendo os principais componentes

### 2.1 RAM — Memória de trabalho

A memória RAM é utilizada temporariamente pelo computador enquanto está ligado.

Suas principais funções são:

- Manter programas e processos em execução.
- Permitir o uso simultâneo de vários aplicativos.
- Trabalhar com várias abas abertas no navegador.
- Armazenar temporariamente informações utilizadas pelo Windows e pelos programas.

Quando o notebook é desligado, os dados armazenados na RAM são perdidos.

**Exemplo:** um notebook com 4 GB de RAM pode apresentar dificuldades ao utilizar navegador, planilhas e outros programas simultaneamente.

### 2.2 SSD — Unidade de armazenamento

O SSD é responsável por armazenar permanentemente os arquivos e programas.

Nele ficam:

- Sistema operacional Windows.
- Programas instalados.
- Documentos.
- Fotos e vídeos.
- Jogos e outros arquivos.

Diferentemente da RAM, os dados permanecem armazenados mesmo quando o notebook é desligado.

### 2.3 HD — Disco rígido tradicional

O HD também é uma unidade de armazenamento, assim como o SSD.

A principal diferença está na tecnologia utilizada.

- HD: utiliza discos magnéticos e componentes mecânicos.
- SSD: utiliza memória flash, sem partes móveis.

O SSD geralmente proporciona inicialização mais rápida do Windows, abertura mais rápida de programas e melhor resposta geral do sistema.

### 2.4 Processador — CPU

É responsável por executar instruções e realizar cálculos.

Sua capacidade influencia diretamente o desempenho do notebook durante a execução de tarefas.

### 2.5 Analogia para memorizar

Imagine uma mesa de trabalho:

- SSD = armário onde os materiais ficam guardados.
- RAM = tamanho da mesa onde você consegue trabalhar.
- Processador = pessoa que executa as tarefas.

Se a mesa for pequena, haverá dificuldade para trabalhar com muitos materiais simultaneamente.

Se o armário for lento, haverá demora para buscar os materiais.

Se a pessoa não conseguir executar as tarefas rapidamente, o trabalho também ficará lento.

---

## 3. Identificação dos sintomas

| Sintoma | Possível causa |
|---|---|
| Lentidão com várias abas abertas | Pouca RAM |
| Windows demora para iniciar | HD lento, inicialização carregada ou problema no sistema |
| Programas demoram para abrir | Armazenamento lento ou outros fatores |
| Notebook trava constantemente | RAM, armazenamento, temperatura ou sistema |
| Disco fica em 100% | Gargalo de armazenamento ou atividade excessiva |
| Notebook esquenta muito | Possível problema de refrigeração |
| Lentidão mesmo sem programas abertos | Processos em segundo plano ou problemas de hardware/software |

Esses sintomas são indicadores, não diagnósticos definitivos.

---

# 4. Roteiro de atendimento

## Etapa 1 — Conversar com a cliente

Antes de iniciar os testes, fazer algumas perguntas:

1. Qual é o principal problema que está enfrentando?
2. A lentidão acontece desde que liga o notebook ou depois de algum tempo?
3. Acontece ao abrir programas específicos ou em tudo?
4. O notebook já foi formatado alguma vez?
5. Já passou por alguma manutenção?
6. Utiliza mais para trabalho, estudos, internet ou programas específicos?
7. Existem arquivos importantes que precisam ser preservados?
8. Possui backup dos arquivos importantes?

**Atenção:** nunca formatar ou executar procedimentos que possam apagar dados sem autorização expressa e sem alinhar a questão do backup.

## Etapa 2 — Identificar o equipamento

Registrar:

- Marca.
- Modelo completo.
- Número de série, quando necessário.
- Processador.
- Quantidade de RAM.
- Tipo de armazenamento (HD ou SSD).
- Capacidade de armazenamento.
- Sistema operacional.
- Condições físicas.
- Condições da bateria.

## Etapa 3 — Realizar o diagnóstico

Inicialmente, apenas coletar informações.

Não executar alterações no sistema antes de entender o problema.

---

# 5. Comandos para diagnóstico

Os comandos abaixo permitem coletar informações sobre o hardware e o sistema operacional.

## 5.1 Identificação do sistema

**CMD:**

```cmd
systeminfo
```

Apresenta:

- Versão do Windows.
- Fabricante e modelo.
- Processador.
- Memória RAM instalada.
- Data de instalação do Windows.
- Tempo desde a última inicialização.

## 5.2 Identificar fabricante e modelo

**PowerShell:**

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Manufacturer, Model, TotalPhysicalMemory
```

Permite identificar o fabricante, modelo e memória física total.

## 5.3 Identificar o processador

**PowerShell:**

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

Apresenta:

- Modelo do processador.
- Quantidade de núcleos.
- Quantidade de processadores lógicos (threads).

### Cores e Logical Processors

Ao identificar o processador pelo PowerShell, são apresentadas duas informações importantes:

- **NumberOfCores:** quantidade de núcleos físicos do processador.
- **NumberOfLogicalProcessors:** quantidade de processadores lógicos reconhecidos pelo Windows.

#### Cores (núcleos físicos)

São os núcleos físicos existentes dentro do processador. Cada núcleo pode executar tarefas independentemente dos demais.

#### Logical Processors (processadores lógicos)

São as unidades lógicas de processamento disponibilizadas ao sistema operacional.

Tecnologias como Intel Hyper-Threading e AMD SMT permitem que um núcleo físico disponibilize mais de uma unidade lógica de processamento.

#### Exemplo

```text
NumberOfCores: 4
NumberOfLogicalProcessors: 8
```

Interpretação:

- 4 núcleos físicos.
- 8 processadores lógicos (threads).

Isso não significa que o processador possui 8 núcleos físicos.

#### Diferenças

| Característica | Cores | Logical Processors |
|---|---|---|
| Significado | Núcleos físicos | Unidades lógicas |
| Origem | Hardware do processador | Núcleos e tecnologia de threads |
| Exemplo | 4 | 8 |

**Observação técnica:** a quantidade de núcleos e processadores lógicos ajuda a compreender a capacidade de processamento, mas não determina sozinha o desempenho do notebook. Também devem ser considerados a geração, arquitetura, frequência e eficiência do processador.

### Frequência do processador (Clock Speed)

A frequência representa a velocidade de operação do processador, medida em GHz (Gigahertz).

1 GHz equivale a 1 bilhão de ciclos por segundo.

#### Frequência base

É a frequência de referência especificada pelo fabricante para determinadas condições de operação.

#### Frequência máxima (Turbo / Boost)

É a frequência que o processador pode atingir automaticamente em determinadas condições, dependendo de temperatura, energia e carga de trabalho.

#### Consultar frequência pelo PowerShell

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name, MaxClockSpeed, CurrentClockSpeed
```

Para apresentar os valores em GHz:

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name,
@{N='Frequencia_Max_GHz';E={[math]::Round($_.MaxClockSpeed/1000,2)}},
@{N='Frequencia_Atual_GHz';E={[math]::Round($_.CurrentClockSpeed/1000,2)}}
```

#### Interpretação

| Informação | Significado |
|---|---|
| Name | Modelo do processador |
| MaxClockSpeed | Frequência máxima informada pelo Windows |
| CurrentClockSpeed | Frequência atual informada pelo Windows |

**Observação técnica:** a frequência varia conforme a carga de trabalho, temperatura e gerenciamento de energia. MaxClockSpeed não representa necessariamente o Turbo máximo oficial do fabricante.

Para confirmar a frequência base e máxima, consultar as especificações técnicas do modelo exato do processador.


## 5.4 Identificar a memória RAM

**PowerShell:**

```powershell
Get-CimInstance Win32_PhysicalMemory |
Select-Object Manufacturer, Capacity, Speed, PartNumber
```

Apresenta:

- Fabricante do módulo.
- Capacidade.
- Velocidade.
- Código da memória.

Para verificar a quantidade total de RAM:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object @{N='RAM_Total_GB';E={[math]::Round($_.TotalPhysicalMemory/1GB,2)}}
```

Exemplo hipotético:

| Módulo | Capacidade |
|---|---:|
| Slot 1 | 4 GB |
| Slot 2 | 4 GB |
| Total | 8 GB |

Observação: a consulta dos módulos não identifica necessariamente todos os slots físicos disponíveis. É necessário confirmar a configuração na documentação do fabricante.
### 5.4.1 Diferença entre memória física e memória virtual

Ao executar o comando `systeminfo` no CMD, o Windows apresenta informações sobre memória física e memória virtual.

É importante saber diferenciar essas informações durante o diagnóstico técnico.

### Memória física (RAM)

Representa a memória RAM instalada e reconhecida pelo Windows.

É utilizada para:

- Executar programas.
- Manter abas abertas no navegador.
- Executar várias tarefas simultaneamente.
- Armazenar temporariamente dados utilizados pelo sistema.

Exemplo:

```text
Memória física total: 8.192 MB
```

Nesse caso, o notebook possui aproximadamente **8 GB de RAM**.

### Memória virtual

É um recurso do Windows utilizado para gerenciar a memória do sistema.

Quando necessário, o Windows utiliza um espaço do armazenamento (SSD ou HD), por meio do arquivo de paginação `pagefile.sys`, para complementar a memória física.

Isso permite que o sistema continue trabalhando mesmo quando a RAM está bastante ocupada.

**Importante:** memória virtual não significa memória RAM instalada.

### Diferenças entre memória física e virtual

| Característica | RAM física | Memória virtual |
|---|---|---|
| Onde funciona | Módulos de RAM | RAM e armazenamento |
| Velocidade | Muito rápida | Paginação em disco é mais lenta |
| Instalação física | Sim | Não |
| Pode receber upgrade? | Sim, se compatível | É gerenciada pelo Windows |
| Utilização | Execução de programas | Gerenciamento e complementação da memória |

### Consultar a memória física pelo PowerShell

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object @{N='RAM_GB';E={[math]::Round($_.TotalPhysicalMemory/1GB,2)}}
```

### Consultar a memória virtual pelo PowerShell

```powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object TotalVirtualMemorySize, FreeVirtualMemory
```

Os valores retornados por essa consulta são apresentados em KB.

### Como interpretar durante o diagnóstico

Exemplo hipotético:

| Informação | Resultado |
|---|---:|
| Memória física total | 8 GB |
| Memória virtual máxima | 12 GB |
| Memória virtual em uso | 4 GB |

Nesse cenário, o notebook possui **8 GB de RAM física**, e não 12 GB.

### O que registrar na ficha técnica?

Registrar a quantidade de memória física instalada e reconhecida pelo Windows.

A memória virtual pode ser consultada adicionalmente quando houver necessidade de investigar pressão de memória ou utilização do arquivo de paginação.

**Dica técnica:** se a utilização da RAM estiver constantemente próxima de 100%, pode existir pressão de memória. Avalie também os processos em execução, a memória disponível e a atividade de paginação antes de recomendar um upgrade.

## 5.5 Identificar HD ou SSD

**PowerShell:**

```powershell
Get-PhysicalDisk |
Select-Object FriendlyName, MediaType, Size, HealthStatus, OperationalStatus
```

Informações apresentadas:

| Informação | Significado |
|---|---|
| FriendlyName | Nome do dispositivo |
| MediaType | Tipo de mídia, quando informado |
| Size | Capacidade |
| HealthStatus | Estado de saúde informado |
| OperationalStatus | Estado operacional |

Valores possíveis de MediaType:

- SSD: unidade de estado sólido.
- HDD: disco rígido tradicional.

**Atenção:** nem todos os dispositivos informam corretamente o tipo de mídia ou a saúde. Um status saudável não garante que o armazenamento esteja perfeito.

## 5.6 Verificar espaço disponível

**PowerShell:**

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
Select-Object DeviceID,
@{N='Total_GB';E={[math]::Round($_.Size/1GB,2)}},
@{N='Livre_GB';E={[math]::Round($_.FreeSpace/1GB,2)}}
```

Apresenta o espaço total e disponível nas unidades locais.

## 5.7 Verificar processos que utilizam mais RAM

**PowerShell:**

```powershell
Get-Process |
Sort-Object WorkingSet -Descending |
Select-Object -First 10 ProcessName,
@{N='RAM_MB';E={[math]::Round($_.WorkingSet/1MB,2)}}
```

Mostra os dez processos que estão utilizando mais memória física naquele momento.

## 5.8 Verificar desempenho pelo Gerenciador de Tarefas

Atalho:

```text
Ctrl + Shift + Esc
```

Abrir a aba **Desempenho**.

Observar:

- CPU: utilização do processador.
- Memória: utilização da RAM.
- Disco: atividade do armazenamento.
- GPU: utilização da placa gráfica.

É importante realizar essa verificação enquanto o notebook apresenta lentidão.

Exemplo:

Se o notebook possui 8 GB de RAM e utiliza aproximadamente 7,5 GB com poucos programas abertos, pode existir pressão de memória.

Entretanto, isso não significa automaticamente que seja necessário realizar um upgrade.

## 5.9 Monitor de Confiabilidade

**CMD ou Executar:**

```cmd
perfmon /rel
```

Abre o Monitor de Confiabilidade do Windows.

Permite observar:

- Falhas de aplicativos.
- Erros do Windows.
- Problemas registrados.
- Histórico de falhas e atualizações.

## 5.10 Informações do Sistema

```cmd
msinfo32
```

Abre a ferramenta Informações do Sistema.

Apresenta detalhes de hardware, componentes e ambiente de software.

---

# 6. Como decidir entre upgrade e formatação?

| Situação encontrada | Possível solução |
|---|---|
| 4 GB de RAM e utilização elevada | Avaliar upgrade de RAM |
| 8 GB de RAM com utilização constantemente elevada | Avaliar upgrade para 16 GB |
| HD tradicional e inicialização muito lenta | Avaliar substituição por SSD |
| SSD quase cheio | Avaliar liberação de espaço |
| Muitos programas na inicialização | Revisar programas de inicialização |
| Windows corrompido ou com problemas persistentes | Considerar reparação ou formatação |
| Superaquecimento | Avaliar refrigeração e limpeza interna |
| SSD apresentando falhas | Priorizar backup e diagnóstico do armazenamento |

**Importante:** formatar não resolve limitações físicas de hardware.

Um notebook com pouca RAM ou HD lento pode continuar apresentando lentidão mesmo depois de uma formatação.

---

# 7. Verificar compatibilidade para upgrades

Antes de recomendar a compra de componentes, verificar:

1. Quantos slots de memória existem?
2. Quantos estão ocupados?
3. Existe memória soldada na placa?
4. Qual é a capacidade máxima de RAM suportada?
5. Qual padrão de memória é compatível (DDR4 ou DDR5)?
6. Qual é o tipo de armazenamento (SATA ou NVMe M.2)?
7. Existe espaço para instalar outro SSD ou será necessário substituir o atual?

### No caso de notebooks Lenovo

Anotar o modelo completo e o Machine Type Model (MTM).

Consultar as especificações oficiais:

https://support.lenovo.com/br/pt

Não comprar peças antes de confirmar a compatibilidade.

---

# 8. Como transmitir confiança à cliente

O profissionalismo está na organização, transparência e clareza das informações.

### Apresentação inicial

"Vou fazer uma avaliação inicial do notebook para identificar o que pode estar causando a lentidão.

Primeiro, vou verificar as configurações de hardware, o uso de memória, o armazenamento e o funcionamento do Windows.

Depois dessa análise, consigo te passar um diagnóstico e explicar se vale mais a pena fazer algum upgrade, manutenção ou uma reinstalação do sistema.

Antes de qualquer procedimento, vou te apresentar o que encontrei e os valores envolvidos para sua aprovação."

### Se a cliente perguntar se precisa formatar

"Ainda não consigo afirmar se a formatação será necessária. Quero primeiro verificar se a lentidão está relacionada ao hardware ou ao próprio Windows, porque formatar nem sempre resolve esse tipo de problema."

---

# 9. Cuidados importantes

- Fotografar o estado físico do notebook antes de começar.
- Confirmar se o carregador foi entregue.
- Perguntar sobre arquivos importantes.
- Não acessar documentos pessoais desnecessariamente.
- Não solicitar nem anotar senhas sem necessidade.
- Não realizar formatação sem autorização.
- Não prometer que um upgrade resolverá todos os problemas.
- Apresentar o diagnóstico e o orçamento antes da execução.
- Priorizar a preservação dos dados quando houver suspeita de falha no armazenamento.
- Não executar comandos de reparação, limpeza agressiva ou alteração de partições sem entender os riscos e obter autorização.

---

# 10. Exemplo prático de diagnóstico

### Situação hipotética

Notebook Lenovo:

| Componente | Configuração |
|---|---|
| Processador | Intel Core i3 |
| RAM | 4 GB |
| Armazenamento | HD 500 GB |
| Sistema | Windows 10 |

**Problemas relatados:**

- Demora para ligar.
- Trava ao abrir o navegador.
- Lentidão com poucas abas abertas.

### Possível recomendação

Avaliar:

1. Upgrade de RAM, caso seja compatível.
2. Substituição do HD por SSD.
3. Verificação da saúde do HD.
4. Análise dos programas que iniciam com o Windows.
5. Verificação do estado do sistema operacional.

A recomendação definitiva deve ser feita somente depois dos testes.

---

# 11. Checklist de atendimento

- [ ] Conversar com a cliente.
- [ ] Identificar os sintomas.
- [ ] Perguntar sobre backup.
- [ ] Fotografar o equipamento.
- [ ] Identificar modelo e número de série.
- [ ] Identificar o processador.
- [ ] Verificar a quantidade de RAM.
- [ ] Identificar HD ou SSD.
- [ ] Verificar capacidade e espaço disponível.
- [ ] Analisar consumo de CPU.
- [ ] Analisar consumo de RAM.
- [ ] Analisar atividade do disco.
- [ ] Verificar histórico de erros.
- [ ] Consultar compatibilidade para upgrade.
- [ ] Registrar os resultados.
- [ ] Apresentar o diagnóstico.
- [ ] Elaborar orçamento.
- [ ] Aguardar autorização da cliente.

---

# 12. Referências técnicas

- Suporte oficial Lenovo: https://support.lenovo.com/br/pt
- Documentação Microsoft — systeminfo: https://learn.microsoft.com/pt-br/windows-server/administration/windows-commands/systeminfo
- Documentação Microsoft — PowerShell: https://learn.microsoft.com/pt-br/powershell/
- Documentação Microsoft — Windows Performance: https://learn.microsoft.com/pt-br/windows-hardware/test/wpt/

---

**Objetivo profissional:** desenvolver uma metodologia de diagnóstico baseada em evidências, identificar corretamente as causas de lentidão e recomendar soluções tecnicamente adequadas, evitando procedimentos desnecessários e preservando os dados do cliente.