# PULNET Rack Monitor

Programa da **PULNET Tecnologia** para documentar a infraestrutura de rede de um cliente: o rack em 3D, os cabos de rede e de energia, a topologia, a rede e o histórico de alterações. Ele também **monitora os equipamentos** (ping ou porta TCP) e mostra quem está fora do ar.

Ele é instalado num computador ou servidor do cliente e fica disponível pelo navegador para qualquer máquina da rede local, sem instalar nada nas outras máquinas.

A partir da versão 0.9.2, cada servidor pode também ser **vinculado ao painel central da PULNET**, onde a equipe vê todos os clientes num lugar só, com uma [tela para TV](#tela-de-tv). Veja [Painel central da PULNET](#painel-central-da-pulnet).

| Arquivo da release | Para quê |
|---|---|
| `PULNET-Rack-Monitor-Setup-<versão>.exe` | **Agente**: instalar no servidor de cada cliente |
| `PULNET-Central-Setup-<versão>.exe` | **Painel central**: instalar só no servidor da PULNET |
| `atualizacao.json` e `atualizacao-central.json` | Usados pela atualização automática (agente e painel); não é preciso baixar |

---

## O que você precisa

- Windows 10, Windows 11 ou Windows Server, 64 bits.
- Permissão de administrador para instalar.
- Um navegador atualizado (Chrome, Edge ou Firefox).
- Internet só para receber atualizações. O resto funciona sem internet.

## Instalar

1. Baixe a versão mais recente em **<https://github.com/Feehlx0/pulnet-rack-releases/releases/latest>** (arquivo `PULNET-Rack-Monitor-Setup-<versão>.exe`).
2. Execute o instalador.
   - O instalador ainda não tem assinatura digital. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**.
3. Siga as telas:
   - **Senha de edição** (obrigatória, mínimo 6 caracteres): quem souber essa senha pode alterar a documentação.
   - **Senha de visualização** (opcional): deixe em branco para qualquer pessoa da rede local poder ver, sem editar.
   - **Porta:** deixe `8080`, a menos que ela já esteja em uso.
   - **Importar documentação:** deixe em branco para começar do zero.
4. No fim, marque **Abrir no navegador**.

O programa fica instalado como **serviço do Windows**: ele sobe sozinho com o computador, mesmo sem ninguém logado.

Para acessar:

- no próprio computador: `http://localhost:8080`
- de outra máquina da rede: `http://NOME-DO-COMPUTADOR:8080` ou `http://IP-DO-COMPUTADOR:8080`

O passo a passo completo, com os caminhos dos arquivos e os comandos de manutenção, está no `INSTALACAO.md`, que fica na pasta do programa (`C:\Program Files\PULNET Rack Monitor\`).

## Primeiros passos: montar um cliente do zero

Numa instalação nova, a página abre com um rack vazio.

1. Clique em **Editar** e digite a senha de edição.
2. **Cliente e rack:** com nada selecionado, o painel da direita mostra **Dados do rack**. Preencha o nome do cliente, o nome do rack, o local e o tamanho (U).
3. **Equipamentos:** clique em **Adicionar equipamento**. No campo **Modelo do catálogo**, digite parte do nome (ex.: `ccr`, `usw`, `poweredge`) e escolha da lista: tipo, altura e portas vêm preenchidos. Para um modelo que não está no catálogo, cadastre uma vez e use **Salvar como modelo**. A busca mostra todos os modelos, e cada um indica onde pode ir. Se o escolhido não couber no local selecionado (ex.: um firewall de mesa com "No rack"), o app avisa e você escolhe o local no campo de cima; o modelo continua preenchido. Em uma bandeja, cada equipamento novo entra no primeiro espaço livre. No painel do equipamento, **Posição lateral** e **Frente / fundo** ajustam a posição, e **Encaixar no espaço livre** reposiciona. Equipamentos sobrepostos aparecem como "sobreposto" na lista de unidades.
4. **Mais racks:** use **+ Novo rack** na barra de racks.
5. **Fora do rack:** câmeras, access points e estações também podem ser cadastrados e ligados ao rack.
6. **Cabos de rede:** abra um equipamento e clique numa porta para escolher o destino. Também dá para fazer pela aba **Conexões**.
7. **Energia:** abra a régua ou o nobreak e clique na tomada para escolher o equipamento.
8. **Rede:** na aba **Rede**, cadastre as faixas de IP, os links de internet, o DNS e o domínio.
9. **Monitoramento:** preencha o **IP** do equipamento. Se ele não responder a ping, escolha **Porta TCP** na seção **Monitoramento** (ex.: 3389 para Windows, 443 para a página do modem). Em firewalls, switches gerenciáveis e nobreaks com placa de rede, escolha **SNMP** para ver também os reinícios e o status de cada interface: cadastre antes a community ou o usuário v3 em **Arquivo → Credenciais SNMP…** (passo a passo no `INSTALACAO.md`). Depois do primeiro teste, marque em **Interfaces importantes** as que não podem cair (WAN, uplink, link entre switches): se uma delas cair, o equipamento fica **com alerta** (bolinha laranja), aqui, na central e na TV.
10. Clique em **Salvar**. Cada salvamento pede uma descrição e guarda um backup da versão anterior.

## O que dá para fazer

| Onde | O quê |
|---|---|
| **Rack 3D** | Gire, aproxime e veja de frente, 3/4, lateral, topo e fundo. Ligue e desligue porta, cabos de rede, cabos de energia, painéis e etiquetas. Os LEDs mostram o estado de cada equipamento: verde online, **amarelo quando responde devagar** (mais de 150 ms) e vermelho piscando quando está fora do ar. |
| **Topologia** | Árvore da rede, do link de internet até cada equipamento. |
| **Conexões** | Tabela de todos os cabos, por rack ou de todos os racks. |
| **Rede** | Faixas de IP, links de internet, DNS e domínio. |
| **Histórico** | Quem alterou o quê e quando. Em **Versões guardadas no servidor**, dá para baixar ou restaurar uma versão anterior. |
| **Busca** (Ctrl+K) | Procura por nome, IP ou hostname. |
| **Rastrear caminho até a internet** | Mostra por onde um equipamento chega até o link de internet. |
| **Arquivo → Imprimir / salvar PDF** | Documentação pronta para imprimir. |
| **Arquivo → Baixar cópia offline** | Um arquivo HTML único que abre em qualquer computador, sem o programa. |
| **Arquivo → Exportar versão cliente** | Cópia só para visualização, para entregar ao cliente. Você escolhe se vão fotos, dados de rede, IPs e histórico. Nº de série e observações internas nunca vão. |
| **Arquivo → CSV** | Exporta e importa equipamentos e conexões em planilha. |
| **Arquivo → Carregar dados de outro arquivo HTML** | Traz a documentação de um HTML gerado antes. |
| **Arquivo → Alertas por e-mail** | Avisa a equipe por e-mail quando um equipamento fica fora do ar e quando volta. Veja abaixo. |

## Alertas por e-mail

Em **Arquivo → Alertas por e-mail…** (pede a senha de edição), configure uma conta de envio e os destinatários e clique em **Salvar e enviar e-mail de teste**.

- **Microsoft 365:** `smtp.office365.com`, porta 587, STARTTLS. A caixa de envio precisa ter "SMTP autenticado" liberado no admin do 365.
- **Gmail:** `smtp.gmail.com`, porta 587, STARTTLS, com uma **senha de app** (não a senha normal da conta).

O e-mail sai quando um equipamento monitorado fica fora do ar além do tempo configurado (padrão: 5 minutos), para uma reinicialização rápida não gerar alarme. Várias quedas próximas vão num e-mail só, e outro e-mail avisa quando o equipamento volta. Para um equipamento que pode desligar sem problema, desmarque **Enviar alerta por e-mail quando cair** na seção **Monitoramento** dele.

Nos equipamentos monitorados por SNMP, o e-mail também avisa quando uma **interface importante** fica com problema pelo mesmo tempo e quando o equipamento **reinicia** (dá para desligar o aviso de reinício na mesma tela, para todos, ou só em um equipamento: desmarque **Enviar e-mail quando reiniciar** na seção Monitoramento dele, útil em switches que avisam reinício sem ter reiniciado).

**Limites (0.9.9+):** na mesma tela, a seção **Limites** define quando um equipamento fica **com alerta** mesmo respondendo: disco ≥ 90%, temperatura ≥ 75 °C, CPU ≥ 90%, memória ≥ 95%, interface importante usando ≥ 90% da velocidade e latência ≥ 200 ms. CPU, memória, uso de interface e latência só contam depois de ficarem acima pelo **tempo acima** (padrão 15 min); disco e temperatura contam na hora. **0** desliga um limite. Um equipamento pode ter os seus em **Editar → Monitoramento → Limites deste equipamento** (vazio usa o geral; 0 desliga só nele). Passou do limite: bolinha laranja no rack, na central e na TV, a linha **Acima do limite** no painel do equipamento e, com os alertas ligados, e-mail (e outro quando volta ao normal).

Com SNMP, o painel do equipamento também mostra **CPU, memória, discos e temperatura** (quando o equipamento informa) e o **tráfego** de cada interface. Em **Editar → Monitoramento**, a seção **Portas e interfaces** liga cada porta documentada à interface do equipamento (o programa acerta sozinho na maioria dos switches; corrija o que ficar errado). Ligadas, as portas do switch acendem no rack 3D e o cabo de uma porta que perdeu o link fica **vermelho** no 3D e na topologia.

O servidor guarda um **histórico** do monitoramento: um ponto por minuto por 30 dias e médias por hora por 13 meses (em `historico\`, poucos MB por mês). Ele aparece no **Dashboard** da central (gráficos e relatório mensal de disponibilidade). O tráfego guardado é o das **interfaces importantes**: marque a WAN e os uplinks para ter os gráficos deles. O relatório mensal sai em A4 no **papel timbrado da PULNET** (Imprimir / salvar PDF), pronto para enviar ao cliente.

A senha do e-mail fica guardada no servidor, criptografada pelo Windows, e nunca aparece de volta na tela.

### Servidores Windows (0.9.11+)

Para servidores Windows do cliente (AD, SQL, arquivos, sistema), escolha o teste **Windows (WMI)** em **Editar → Monitoramento**. O agente lê pelo WMI, sem instalar nada no servidor:

- **CPU, memória e discos**: entram nos **limites** (ex.: disco ≥ 90%), no histórico e no Dashboard, como no SNMP;
- **tempo ligado e reinícios**;
- **serviços importantes**: clique em **Testar agora**, busque e marque os serviços que não podem parar (SQL Server, backup, sistema do cliente). Se um deles parar, o servidor fica **com alerta** e, com os alertas ligados, a equipe recebe um e-mail ("serviço … parou").

**Credencial:** o próprio servidor onde o agente está instalado não precisa de nada. Para os outros, crie em **Arquivo → Credenciais SNMP e Windows…** um perfil do tipo **Windows** com um usuário do domínio (`DOMINIO\\usuario`) e a senha, e escolha-o no equipamento. A senha fica criptografada no servidor do agente e nunca volta para a página.

**No servidor monitorado:**

1. **Firewall:** libere a regra **Instrumentação de Gerenciamento do Windows (WMI-In)** para o IP do servidor do agente (no domínio, dá para ligar por GPO).
2. **Permissão:** o mais simples é colocar o usuário de monitoramento no grupo **Administradores** do servidor. Para um usuário só de leitura: adicione-o aos grupos **Usuários do Monitor de Desempenho** e **Usuários COM Distribuídos** e, em `wmimgmt.msc` → Propriedades → Segurança → `Root\\CIMV2`, dê **Habilitar conta** e **Habilitação remota**. Se o teste ler CPU e discos mas não listar serviços, falta permissão de leitura dos serviços (use o grupo Administradores).

Mensagens comuns no teste: "servidor RPC indisponível" (desligado, nome não resolve ou firewall), "acesso negado" (permissão), "usuário ou senha recusados".


## Atualizações

O programa procura versões novas uma vez por dia. Quando houver uma, quem entrou com a senha de edição vê o botão **Atualizar para X** no topo da página. Também dá para verificar na hora em **Arquivo → Verificar atualizações…**.

Ao clicar, o programa baixa a versão nova, confere a assinatura digital da PULNET e se instala sozinho. Em cerca de 1 minuto a página recarrega na versão nova. Dados, senhas e backups são mantidos.

Sem internet no servidor, baixe o instalador novo pelo link acima e execute-o por cima. Deixe as senhas em branco para manter as atuais.

## Painel central da PULNET

O painel central junta todos os clientes numa tela só. Para cada cliente, ele mostra:

- se o servidor do cliente está conectado;
- quantos equipamentos estão online e quem está fora do ar;
- o rack 3D, a topologia e o monitoramento ao vivo.

Pela central, conforme o nível de cada pessoa, também dá para **editar o rack**, configurar o monitoramento e os alertas por e-mail, ver e restaurar backups e atualizar o programa do cliente. Tudo isso é gravado no servidor do cliente, que continua sendo a cópia oficial. Uma alteração feita direto no servidor do cliente chega à central em cerca de 10 segundos.

Há também uma **tela para TV** (modo kiosk), que passa os racks dos clientes sozinha. Veja [Tela de TV](#tela-de-tv).

**Como o servidor do cliente se liga à central:**

- **Quem abre a conexão é o servidor do cliente**, por HTTPS de saída (porta 443). No cliente não é preciso abrir porta nenhuma.
- **O que ele manda:** o estado do monitoramento e, quando a documentação muda, a documentação.
- **O que a central não consegue:** executar qualquer coisa no servidor do cliente. Ele só atende uma lista fixa de pedidos (salvar a documentação, backups, alertas e atualização) e só instala atualizações assinadas pela PULNET.
- **Sem internet:** se a internet do cliente ou da PULNET cair, o servidor do cliente continua funcionando normalmente. Quando a conexão volta, ele se reconecta sozinho.

### Vincular um cliente (uma vez só)

1. No painel central, um administrador (ou um técnico N3) clica em **+ Novo cliente** e recebe um **código de vínculo**. O código vale 24 horas e só pode ser usado uma vez.
2. No servidor do cliente, com o programa **0.9.2 ou mais novo**, abra o PowerShell **como administrador** e rode:

   ```powershell
   & "C:\Program Files\PULNET Rack Monitor\pulnet-rack.exe" vincular -central https://painel.pulnet.com.br CODIGO
   ```

3. Em alguns segundos o cliente aparece como conectado no painel.

Depois disso, o código não é mais usado: o servidor recebe um certificado próprio, que vale **10 anos**, e continua ligado mesmo depois de reinícios e atualizações. Só é preciso vincular de novo se o servidor do cliente for trocado ou formatado, ou se alguém desvincular. Para desligar do lado do cliente, rode `pulnet-rack.exe desvincular`.

### Instalar o painel (só no servidor da PULNET)

1. Baixe o `PULNET-Central-Setup-<versão>.exe` da mesma release do programa e execute.
2. Escolha **Servidor da PULNET** e informe:
   - o domínio (`painel.pulnet.com.br`);
   - a porta (`443`);
   - as redes da LAN e da VPN, que são as únicas que veem o painel;
   - o primeiro administrador.
3. Abra `https://painel.pulnet.com.br` pela LAN ou pela VPN. No primeiro acesso, configure a verificação em duas etapas (2FA) no Google ou Microsoft Authenticator.

Para **testar numa máquina qualquer**, escolha **Teste nesta máquina** e abra `https://localhost`. O navegador vai avisar que o certificado não é confiável; nesse modo é normal: clique em **Avançado → Continuar**. O comando de vínculo mostrado pelo painel já inclui o certificado de teste.

### Atualizar o painel

A partir da **0.9.6**, o painel se atualiza sozinho, pelo próprio painel. Quem está na 0.9.5 ou anterior precisa instalar a 0.9.6 por cima uma vez, à mão; as configurações e as contas são mantidas.

- O painel procura versões novas uma vez por dia. Quando há uma, os **administradores** veem uma faixa no topo com **Ver o que mudou e atualizar**. Para verificar na hora, use **Procurar atualização**, no rodapé.
- Ao confirmar, o painel baixa a versão nova, confere a assinatura digital da PULNET e se instala sozinho. Em cerca de 1 minuto ele volta na versão nova. Configuração, contas e clientes são mantidos, ninguém precisa entrar de novo e as TVs continuam passando.
- A versão anterior fica guardada no servidor (`pulnet-central-anterior.exe`), caso seja preciso voltar. O passo a passo está no `CENTRAL.md`, na pasta do programa.

As sessões ficam gravadas no servidor: reiniciar o painel (atualização, reinício do Windows, queda de energia) não desloga ninguém. Cada login continua valendo 12 horas.

### Usuários e níveis

Cada pessoa da equipe entra com **o seu usuário, a sua senha e o 2FA**. Os administradores cadastram as pessoas na aba **Usuários**. Quem é cadastrado recebe uma **senha provisória** e escolhe a própria senha no primeiro acesso.

| Nível | O que pode fazer |
|---|---|
| **Dashboard** | Só a **tela de TV** dos clientes escolhidos, sem o painel e sem alterar nada. Serve para a TV da PULNET ou para entregar a um cliente o dashboard só dele |
| **N1 · Visualização** | Ver os racks e o monitoramento dos clientes liberados para ele |
| **N2 · Edição e alertas** | Tudo do N1, mais editar os racks pela central (com o agente do cliente conectado, 0.9.3 ou mais novo) e configurar o monitoramento e os alertas por e-mail |
| **N3 · Gestão de clientes** | Tudo do N2, mais ver e restaurar backups, cadastrar clientes, gerar código de vínculo, desvincular e atualizar agentes pela central |
| **Administrador** | Vê todos os clientes, faz tudo do N3, remove clientes e gerencia os usuários |

Nos níveis Dashboard, N1, N2 e N3, você escolhe se a pessoa vê **todos os clientes** ou **só alguns**. Uma conta Dashboard sem nenhum cliente marcado não vê nenhum: "todos os clientes" precisa ser escolhido de propósito.

Tudo isso pela central exige o agente do cliente conectado e na versão 0.9.3 ou mais nova; o que é gravado vai para o servidor do cliente, que continua sendo a cópia oficial.

### Relatório mensal por e-mail (0.9.11+)

Na aba **Relatório mensal** do painel (só administradores), a central envia sozinha, todo mês, o relatório de disponibilidade do mês anterior para cada cliente marcado, no papel timbrado da PULNET (HTML no corpo do e-mail). Configure o dia e a hora, o SMTP e o remetente da PULNET, a cópia para a PULNET e os destinatários de cada cliente. **Enviar teste…** manda o relatório de qualquer mês para o e-mail que você escolher. Os agentes precisam estar na 0.9.8 ou mais nova.

### Tela de TV

Em `https://painel.pulnet.com.br/tv` (ou pelo botão **Modo TV** do painel), os clientes passam um por um, em tela cheia, sem ninguém mexer:

- **Rack de frente:** cada rack aparece inteiro e de frente. Depois a câmera desce por partes, de cima para baixo, com uma legenda de cada equipamento: modelo, IP e se está online (com o tempo de resposta), lento ou fora do ar.
- **Equipamento fora do ar:** a câmera aproxima de cada um (até 3 por rack) e mostra há quanto tempo está fora e o erro.
- **Topologia** do cliente.
- **Ao vivo:** pulsos de luz correm pelos cabos de rede; o cabo de um equipamento fora fica vermelho e parado. No canto aparecem os links de internet com o tempo de resposta.
- **Faixa de cima:** logo e nome do cliente, se o servidor dele está conectado e "N fora do ar · o primeiro caiu há X min". Cliente com problema fica com destaque vermelho, sem parar o rodízio.
- **Visão geral:** uma vez por volta, uma tela com um cartão por cliente.
- **Rodapé:** totais, a lista de clientes, a hora e os **últimos eventos** (equipamento caiu ou voltou) das últimas 24 horas.

**Para montar uma TV:**

1. Em **Usuários**, crie uma conta **Dashboard** para essa TV e escolha os clientes. Use uma conta para cada TV.
2. Na seção **Tela de TV** da conta, escolha:
   - o título;
   - quantos segundos, no mínimo, cada cliente fica na tela;
   - o que mostrar (rack 3D, topologia, visão geral);
   - a ordem (alfabética, com alerta primeiro ou manual);
   - o **modo noturno**: em um horário escolhido, a TV mostra só a visão geral, com a tela escurecida.
3. No computador da TV, abra o Edge em tela cheia:

   ```powershell
   msedge --kiosk https://painel.pulnet.com.br/tv --edge-kiosk-type=fullscreen
   ```

   Entre com a conta da TV e configure o 2FA na primeira vez.

As mudanças feitas na conta chegam à TV em até 15 segundos. A lista de usuários mostra se a TV está conectada ("TV vista há X s"), e o botão **Recarregar TV** recarrega a tela à distância. Se o painel ficar fora do ar, a TV continua mostrando a última tela, com um aviso, e volta sozinha.

Com o mouse sobre a TV aparecem os controles: ◀ ⏸ ▶. No teclado: espaço pausa e as setas trocam de cliente.

## Onde ficam os dados

Tudo fica em `C:\ProgramData\PULNET Rack Monitor\` (documentação, backups, configuração e logs). Nem a atualização nem a desinstalação apagam essa pasta.

Se a máquina já teve o programa, a instalação aproveita os dados que estiverem lá. Para começar do zero, renomeie essa pasta antes de instalar.

## Problemas comuns

| Problema | O que fazer |
|---|---|
| A página não abre de outra máquina | Teste `http://localhost:8080` no próprio servidor. Se lá funcionar, confira se as duas máquinas estão na mesma rede local: o firewall só libera a rede local. |
| O selo mostra "Servidor sem resposta" | O serviço parou ou o servidor saiu da rede. Veja `C:\ProgramData\PULNET Rack Monitor\logs\pulnet-rack.log`. |
| Equipamento sempre fora do ar, mas funcionando | Ele provavelmente não responde a ping. Troque o teste para **Porta TCP**. |
| Teste SNMP com "sem resposta SNMP" | Confira se o SNMP está ativo no equipamento, a community (com community errada ele não responde) e se a porta UDP 161 está liberada para o servidor do agente. Use **Testar agora** na seção Monitoramento. |
| SNMPv3 com "sem resposta", mas tudo parece certo | Alguns equipamentos não respondem a v3 mesmo com ele ligado (ex.: APs Omada). Teste um perfil **v2c**. |
| Controladora Omada (OC200/OC300) não responde a SNMP | Ela não tem SNMP: o SNMP do site da Omada vale para os switches, APs e gateway adotados. Monitore a controladora por **Porta TCP 443**. |
| O e-mail de teste não chega | Leia a mensagem de erro na própria tela de alertas e confira a pasta de spam. No Microsoft 365, o "SMTP autenticado" precisa estar liberado para a caixa; no Gmail, use senha de app. |
| Esqueci a senha de edição | No servidor, abra o PowerShell como administrador em `C:\Program Files\PULNET Rack Monitor\` e rode `.\pulnet-rack.exe definir-senha`. |
| A porta 8080 já está em uso | Rode o instalador de novo e escolha outra porta. |
| `vincular` diz "código de vínculo inválido ou vencido" | O código vale 24 horas e só serve uma vez, e gerar outro invalida o anterior. Gere um novo no painel e use o último. |
| `vincular` diz que não é reconhecido | O programa está numa versão anterior à 0.9.2. Atualize antes de vincular. |
| No painel, o cliente aparece "Agente sem contato" | O servidor do cliente está desligado, sem internet ou com a saída HTTPS (443) bloqueada. Veja `logs\pulnet-rack.log` no servidor do cliente: as linhas que começam com "central:" dizem o motivo. |
| O painel central não abre | Ele só abre pela LAN ou pela VPN da PULNET; de fora, conecte a VPN antes. |
| A TV mostra muitos equipamentos "fora do ar" de uma vez | Confira se o computador da TV e o servidor do cliente estão conectados (VPN, internet). Quando o monitoramento não alcança a rede do cliente, tudo aparece como fora. |
| A TV voltou para a tela de login | O login dura 12 horas, ou a conta foi desativada ou redefinida. Entre de novo: depois do login ela volta sozinha para a tela de TV. |
| A atualização do painel não voltou | O painel avisa depois de 4 minutos. No servidor, veja `logs\atualizacao-<versão>.log` na pasta de dados do painel e siga o `CENTRAL.md` (seção "Atualizar a central") para voltar à versão anterior. |

## Desinstalar

**Configurações → Aplicativos → PULNET Rack Monitor → Desinstalar.** O serviço e a regra de firewall são removidos. A pasta de dados continua lá; apague-a à mão só se tiver certeza.

## Testando? Conte o que achou

Ao relatar um problema, mande:

- a versão (aparece em **Arquivo → Verificar atualizações…**);
- o que você fez, o que esperava e o que aconteceu;
- se possível, um print e o arquivo `C:\ProgramData\PULNET Rack Monitor\logs\pulnet-rack.log`.

Não mande a documentação de um cliente real por canais abertos: ela tem IPs e dados da rede dele.
