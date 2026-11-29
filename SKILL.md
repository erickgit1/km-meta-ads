---
name: km-meta-ads
description: Padrão da agência KM (Erick) para analisar, otimizar e criar campanhas Meta Ads (Facebook/Instagram) dos clientes — nomenclatura KM, todas as opções Advantage/IA desligadas, só Instagram, localização apenas na cidade, checagem de orçamento diário, alertas de custo por mensagem e fluxo de entrega em rascunho. Use sempre que o Erick pedir análise, otimização, criação ou revisão de campanhas, conjuntos, públicos ou criativos no Meta Ads de qualquer cliente (ex.: Lucas TEC, Farmacris), inclusive pelo Gerenciador de Anúncios no Chrome. Tem prioridade sobre as skills genéricas de Meta Ads (meta-ads, meta-ads-analyzer, ads-meta) quando houver conflito.
---

# KM — Análise e otimização de Meta Ads

Skill viva: o Erick vai atualizando estas regras. Quando ele der uma regra nova ou corrigir algo, **adicione aqui** (seção certa + linha no Histórico) e avise que a skill foi atualizada.

**Backup no GitHub:** a skill fica salva no repositório privado `erickgit1/km-meta-ads` (https://github.com/erickgit1/km-meta-ads). Toda vez que atualizar este arquivo, subir a versão nova lá (não há git/gh no PC: copiar o SKILL.md para a pasta da sessão → no Chrome dele, abrir `github.com/erickgit1/km-meta-ads/upload/main` → enviar o arquivo → commit "Atualiza skill (DD.MM.AA)") e avisar que foi salvo.

## 1. Regras fixas (nunca quebrar sem pedido explícito)

### Nomenclatura (tudo em MAIÚSCULO)
- **Campanha:** `KM | MÊS AA | OBJETIVO | DD.MM.AA`
  - Ex.: `KM | NOV 26 | ENG + MSG | 17.11.26`
  - Objetivos: `LEAD + WHATSAPP`, `VENDAS + WHATSAPP`, `ENG + MSG`, `TRAFEGO` (tráfego = só para seguidor; se for para outro destino, identificar no nome).
- **Conjunto:** `NN | LOCAL | H + M | INT. INTERESSE | IDADE | POS. IG | DD.MM.AA`
  - Numeração começa em `00` e segue a sequência da campanha (00, 01, 01.1, 02…).
  - Sexo: `H` = homem, `M` = mulher, `H + M` = aberto.
  - Ex.: `02 | VITÓRIA E REGIÃO | H + M | INT. BLACK FRIDAY | 26-60 | POS. IG | 27.11.26`
  - Se a conta já usa uma ordem de campos um pouco diferente, **siga a ordem da conta**.
- **Anúncio:** `NN | NOME CURTO DO CRIATIVO` — ex.: `00 | CARD 1 BLACK`, `01 | CRIATIVO FRALDAS`.

### Desligar TODA a IA / Advantage da Meta
- Público Advantage+ → **desativado**.
- Localização → **desmarcar "Alcançar mais pessoas com probabilidade de responder aos seus anúncios"** (alguns conjuntos/contas vêm com isso marcado — sempre conferir).
- Posicionamentos Advantage+ → **desativado**; **só Instagram**.
- **"Permitir gasto limitado em posicionamentos excluídos" (5%)** → desmarcado.
- Criativo Advantage+ / aprimoramentos de criativo → todos desligados.
- Mídia relacionada → desligada. Anúncios com vários anunciantes → desligado.
- **Catálogo no criativo → sempre desconectado/desativado.** A Meta às vezes puxa catálogo de **outro cliente**. Só conectar catálogo quando ele avisar.
- Ajuste de proporção / taxa de proporção da imagem → desligado (usar a imagem como está).
- Ao **duplicar** conjunto/anúncio, a Meta abre um pop-up com recomendações Advantage+ pré-marcadas → **desmarcar todas** antes de continuar.
- Nunca clicar em "Aplicar" nas sugestões da Meta (público Advantage+, ampliar localização, mais destinos, orçamento recomendado etc.).

### Público e localização
- **Manter idade, gênero e localização iguais aos conjuntos que já estão rodando**, salvo pedido explícito.
- **Localização por cidade = "apenas a cidade" (Mais de 0 mi), sem raio.** Cidade nova (ex.: Moreno) entra só como a cidade. Se não estiver claro, **perguntar** se é só a cidade ou se ele quer raio.
- Interesses precisam fazer sentido para **quem compra** o produto/serviço do cliente (pensar do ponto de vista do comprador). Desconfiar de interesses com nome parecido mas de outro assunto (ex.: "Câmeras (photography)" ou "Segurança de computadores" para quem vende CFTV).
- Muitos interesses de nicho deixaram de existir na Meta; se não achar, usar os mais próximos e **avisar quais foram usados**.

### Tamanho estimado do público (sempre conferir)
- Para **cada conjunto** criado ou analisado, ler o **"Tamanho estimado do público"** no Gerenciador e informar ao Erick.
- Se o público estiver **pequeno para o orçamento**, **avisar antes de entregar** e propor estratégias. Ele decide; não mudar sozinho.
  - Referência dele: **7 a 8 mil pessoas para R$ 8,50/dia é pouco** → a frequência passa de 2 muito rápido. **8 a 10 mil para R$ 8,50/dia já está ok** (não precisa alarmar, mesmo a Meta marcando "pequeno").
  - Quando o público estiver limitado, a saída dele é **adicionar mais um interesse coerente** (não vários).
  - Conta rápida de apoio: impressões/dia ≈ orçamento ÷ CPM × 1.000 (CPM da conta como base). Comparar com o público para estimar em quantos dias a frequência chega a 2.
- O ponto principal é **avisar antes** e definir a estratégia junto com ele. Não sair empilhando interesses: **muito interesse infla o público demais** e tira o foco. Nada de mudar o público sozinho.
- Monitorar **frequência**: acima de 2 → apontar.

### Orçamento e estrutura
- Estrutura **ABO** (orçamento no conjunto).
- Respeitar o orçamento diário do cliente. Se o valor for mensal: tirar o imposto da Meta e dividir por 30.
- Descontar campanhas que já estão rodando (ex.: tráfego de R$ 6/dia) antes de dividir o restante entre os conjuntos novos.
- **Antes de publicar/ativar qualquer conjunto** (e antes de entregar): saber o orçamento diário disponível do cliente e listar **tudo que está ativo gastando** na conta — incluindo conjuntos ativos dentro de campanha pausada (voltam a gastar quando a campanha é ativada) — somar com o que foi criado e comparar com o limite diário. Se passar, **perguntar** se pode pausar a estrutura antiga ou se fica habilitada. Nunca decidir sozinho.
- Mínimo diário da conta (BRL) é ~R$ 5,70 por conjunto.
- **Orçamento de cada conjunto: sempre perguntar.** Não presumir valor nem estender um valor dito para um grupo a outros conjuntos. Referência dele: **engajamento costuma ser baixo (R$ 5,50–6/dia)**; mensagem e tráfego mais altos — depende da estratégia. Nunca deixar a soma passar do limite diário.

### Conversão / destino
- Meta de desempenho padrão: **maximizar número de conversas** (ele pode testar "maximizar conversões" — só se pedir).
- **Sempre** conferir **Página do Facebook, perfil do Instagram e número de WhatsApp** do cliente, no conjunto e em cada anúncio. O perfil do Instagram precisa estar conectado na identidade do anúncio. Objetivo: **nunca misturar página/Instagram de outro cliente**.
- **Campanha de engajamento: anúncio SEM destino de mensagem** (desmarcar "Adicionar um destino" / sem botão de WhatsApp). Só colocar destino de mensagem em engajamento se ele pedir.
- **Destinos das mensagens:** padrão = **destino manual, só WhatsApp ativo** (Messenger e Instagram Direct desmarcados). Só usar Direct ou Messenger quando ele avisar.
- **Modelo de mensagem (Conversas):** nunca deixar o "Modelo sugerido" da Meta. Ir em **"Modelos salvos"**, abrir cada um, ler a mensagem e escolher o que faz mais sentido para o anúncio. Se não houver modelo salvo, ou nenhum fizer sentido, ou o único não estiver no padrão → **avisar o Erick** para criarem um modelo novo.
- Programação: **data de início = hoje, no horário da criação**; sem data de término quando ele pedir.
- **Programação de anúncios (horários):** se ele **não** pediu janela de horário, **desativar** "Definir uma programação para anúncios" (veicular o dia todo). Não herdar horário de conjunto duplicado.

### Criativos
- **Um vídeo (uma mídia) por anúncio. Nunca mais de um.** Ao montar cada anúncio, conferir que **"Mídia relacionada" / mídias adicionais** está desligado e que não há segunda mídia, variação ou "outras mídias" anexada.
  - Atenção: a Meta pode **adicionar sozinha** uma "Mídia relacionada" (vídeo antigo da conta) depois que você conclui o criativo — aparece no formulário do anúncio como "Mídia relacionada · 1 selecionada(s)". Sempre conferir no formulário depois de concluir e remover pela lixeira (fica "0 de 1 selecionadas").
- **Catálogo de outro cliente:** no anúncio, "Aprimoramentos → Fontes de anúncios: Produtos" e "Opções de exibição: Coleção" podem vir ligados com catálogo de OUTRO cliente da BM (ex.: SOHE no Santo Inácio). Sempre abrir e conferir. **Como desligar (opção escondida):** Aprimoramentos → Fontes de anúncios → Editar → passar o cursor sobre a linha "Catálogo: …" até aparecer o **lápis** → clicar no lápis → clicar no seletor "Catálogo" → seta **←** (volta para a lista de empresas) → **"Não conectado"** → Salvar. Fica "Desativados: Produtos" e a "Coleção" some sozinha.
- **Meta religa sozinha (conferir na revisão final, de preferência lendo o rascunho pelo conector):** destinos Messenger/Instagram Direct no anúncio (volta para os 3 apps) e "Direcionamento detalhado Advantage+" (expansion_all) no conjunto ao abrir/editar. Desligar: destinos → só WhatsApp; Direcionamento detalhado → "Usar direcionamento detalhado original".
- **Copiar anúncio com o mesmo criativo para outro conjunto:** menu "..." do anúncio → Copiar → menu "..." do conjunto destino → Colar. (O ícone de duplicar abre pop-up com recomendação pré-marcada — cancelar.)
- **Página padrão errada:** ao criar conjunto novo no Gerenciador, a Página do Facebook pode vir preenchida com outro cliente (ex.: "Advocacia Que Transforma"). Trocar antes de qualquer coisa.
- **Cidade:** na busca de localização escolher o item do tipo **"Cidade"** (não "Local"/pino) e marcar **"Apenas a cidade atual"** no menu do raio ("Mais de 0km").
- **Upload de vídeo grande (> 10 MB):** não dividir arquivo nem inventar servidor. No anúncio → Configurar criativo → Anúncio em vídeo → janela de Mídia aberta → abrir o **Explorador de Arquivos** do Windows na pasta (ex.: Downloads) e **arrastar o vídeo até o centro da janela de Mídia** (aparece um retângulo azul) e soltar; o upload começa sozinho. Se eu não tiver controle do computador (computer use), pedir para o Erick arrastar.
- Quando ele pedir para **criar** o anúncio (e não duplicar): criar um anúncio novo dentro do conjunto, subir o vídeo, aplicar a nomenclatura e desligar todos os aprimoramentos; repetir em outro anúncio para o próximo vídeo.
- Copy (texto principal): se ele disser que vai escrever depois, **deixar vazio** e avisar que falta a copy. "Copy" = texto/legenda do anúncio (texto principal). Quando ele mandar uma copy por criativo, ler e colocar cada uma no anúncio do vídeo/imagem correspondente.
- **Título padrão dos anúncios: "Converse Conosco"** (salvo pedido diferente).
- Usar criativos **de outubro do ano corrente para cá**; descartar os mais antigos.
- Pode colocar mais de um criativo por conjunto, agrupando por tema (ex.: criativos de fralda no conjunto de fralda).
- Com orçamento baixo e prazo curto, preferir poucos criativos (os que já geraram mensagem mais barata).

### Conta sem histórico → perguntar antes de criar
Se a conta de anúncios **não tem campanha/conjunto para usar de base** (conta zerada, sem histórico, ou nada parecido com o que vai ser criado), **não presumir nada**. Antes de criar, perguntar ao Erick, numa mensagem só:
- **Gênero** (H, M ou H + M)
- **Idade** (faixa)
- **Cidade(s)** e se é **só a cidade ou com raio** (qual raio)
- **Orçamento** (diário ou mensal; se mensal, confirmar o desconto do imposto)
- **ABO ou CBO**
- **Posicionamento** (padrão dele é só Instagram, mas confirmar)
- **Objetivo** da campanha e **meta de desempenho**
- **Interesses / público** desejado (ou se pode sugerir)
- **Página, Instagram e WhatsApp** que vão no anúncio
- **Criativos** a usar
- Data de início e se tem **data de término**

Só criar depois das respostas. Se a conta tem histórico, seguir o que já roda (seção acima) e perguntar apenas o que faltar.

## 2. Alertas imediatos
- **Custo por mensagem acima de R$ 20 → avisar na hora**, mesmo no meio de outra tarefa.
- Campanha pausada / conjunto sem veiculação quando o cliente "não está gerando mensagem" → apontar primeiro.
- Conjunto gastando sem nenhuma mensagem → apontar.
- Comparar resultados **dentro do mesmo objetivo** (mensagem com mensagem, tráfego com tráfego); campanhas de tráfego/sorteio têm meta diferente (entrega/seguidor).

## 3. Fluxo de trabalho

### Análise (somente leitura)
1. Achar a conta (conector Meta Ads ou Gerenciador no Chrome).
2. Ler campanhas, conjuntos e anúncios: status (inclusive `CAMPAIGN_PAUSED`), objetivo, orçamento, público (interesses, idade, gênero, cidades), posicionamentos, opções Advantage, gasto, mensagens, custo por mensagem, CTR, CPM, frequência.
3. Ler texto e imagem dos criativos.
4. Apontar: o que está pausado, o que gasta sem resultado, custo > R$ 20, público incoerente, Advantage ligado, quebra de nomenclatura.

### Criação / otimização
- **Toda alteração no Meta (criar/editar público, conjunto, anúncio, orçamento, status) é feita no Chrome dele, pelo Gerenciador de Anúncios**, para ele acompanhar na tela. O conector Meta Ads serve só para **leitura/conferência**. Motivo: o rascunho criado pelo conector não aparece no Gerenciador dele.
- Coisa que nunca foi feita antes com ele (ex.: público personalizado/semelhante): **perguntar o passo a passo** e ir fazendo junto, não presumir a configuração.
- Para conjuntos novos pode-se **duplicar** um conjunto que já está certo (só Instagram, mesma cidade/idade/gênero) → desmarcar recomendações → editar nome, orçamento e interesses → conferir **cada** configuração (a duplicata herda tudo, inclusive o que não deveria: horário, destinos, modelo de mensagem, status pausado).
- **Duplicar às vezes dá bug:** se no conjunto/anúncio duplicado não der para editar algo (trocar anúncio, posicionamento, número do WhatsApp, desmarcar Instagram/Messenger nos destinos etc.), **não insistir: criar o conjunto/anúncio do zero**.
- **Salvar como rascunho. Não publicar** e não ativar campanha sem ele pedir — ele revisa e clica em Publicar.
- **Não fechar a aba do Chrome** ao terminar: deixar aberta na tela do rascunho para ele revisar por ela.

### Antes de começar a criar
- A conta tem campanhas/conjuntos de base? **Não** → fazer as perguntas da seção "Conta sem histórico" e esperar a resposta.

### Revisão final obrigatória (segunda passada)
Depois de terminar tudo, **antes de dizer que está pronto**, voltar e conferir de novo cada conjunto e **cada anúncio**, item por item, olhando a tela (ou o rascunho pelo conector). Motivo: **a Meta reativa coisas sozinha durante a edição** (mídia relacionada, Advantage, alcançar mais pessoas, catálogo etc.). Se algo voltou a ficar ativo, desativar e conferir de novo. Só então entregar, dizendo que a revisão foi feita.

### Checklist final antes de entregar
- [ ] Nomes no padrão KM, em maiúsculo
- [ ] Orçamento de cada conjunto conferido **no campo do conjunto** (a edição em massa às vezes não aplica)
- [ ] Soma do que está ativo ≤ limite diário (senão perguntar o que pausar)
- [ ] Tamanho estimado do público de cada conjunto informado; se pequeno para o orçamento, avisado com opções
- [ ] Idade, gênero e cidades iguais aos atuais; cidades sem raio
- [ ] "Alcançar mais pessoas" desmarcado; público Advantage+ desativado
- [ ] Só Instagram; gasto de 5% em posicionamentos excluídos desmarcado
- [ ] Criativo Advantage+ / aprimoramentos / geração por IA desligados; mídia relacionada e vários anunciantes desligados
- [ ] Catálogo desconectado no criativo
- [ ] Vídeo/imagem certo em cada anúncio (1 mídia por anúncio)
- [ ] Copy (texto principal/título) correta, sem conteúdo errado ou de outro cliente — ou vazia quando ele pedir
- [ ] Chamada para ação correta (ex.: Enviar mensagem pelo WhatsApp)
- [ ] **Status em todos os níveis** (quando a entrega é para ativar): **campanha ativa**, **conjunto novo ativo** e **cada anúncio/criativo ativo** — duplicata costuma vir pausada. Conferir lendo de volta depois de publicar (não confiar no toggle da tela nem no que foi enviado); a veiculação só começa se os três níveis estiverem ativos
- [ ] Interesses relidos na hora de entregar: o Erick pode ter mexido (ex.: adicionado interesse) — reportar o público como está, inclusive o que ele mudou
- [ ] Página, Instagram e WhatsApp do cliente certo (conjunto e anúncios)
- [ ] Destinos das mensagens: manual, só WhatsApp (salvo pedido)
- [ ] Programação de anúncios desativada (dia todo), salvo janela pedida
- [ ] Modelo de mensagem = modelo salvo adequado (ou avisar para criar um)
- [ ] Início hoje; término conforme pedido
- [ ] Rascunho salvo, nada publicado, aba aberta

## 4. Contexto de clientes (atualizar conforme surgir)
- **Lucas TEC** (CA 4565365903708771): CFTV / câmeras de segurança, alarmes e cerca elétrica (kits Intelbras com instalação). Cidades: Vitória de Santo Antão, Pombos e Glória do Goitá (PE), só a cidade. Idade 26-60, H + M, só Instagram. WhatsApp +55 81 9872-1288, Instagram @lucastec_oficial. Limite R$ 17/dia (Black Friday nov/26).
- **Instituto Santo Inácio (de Loiola)** (CA 1891923741255870, "Komunica Mais - CA 16"): escola (Infantil ao Médio), matrículas 2027. Cidades: Vitória de Santo Antão, Pombos, Glória do Goitá (+ Moreno e Chã de Alegria nos conjuntos de engajamento). Página 211095365576464, IG 17841401116355155. Campanhas: LEAD + MSG (matrículas), TRÁFEGO IG (visita ao perfil), ENGAJAMENTO PUBLI.
- **Farmacris** (CA 655443869699592): farmácia no Janga (Paulista/PE); atende só a região do Janga (CEP do bairro). WhatsApp final 6852. Campanha de tráfego R$ 6/dia + mensagens.

## Histórico de atualizações
- 27.11.26 — Criada a partir das regras do Erick: nomenclatura, Advantage off, só Instagram, cidade sem raio, checagem de orçamento ativo, alerta > R$ 20, entregar em rascunho e manter a aba aberta.
- 27.11.26 — Tamanho estimado do público: informar sempre e avisar quando for pequeno para o orçamento (ref.: 7-8 mil p/ R$ 8,50/dia é pouco; frequência > 2 rápido). Avisar antes e decidir a estratégia com ele; não inflar o público adicionando muitos interesses.
- 27.11.26 — Um vídeo por anúncio (sempre conferir mídia relacionada desligada); criar anúncio novo quando ele pedir (não duplicar); copy pode ficar vazia quando ele avisar.
- 27.11.26 — Duplicar pode dar bug (se não editar, criar do zero); destinos só WhatsApp; conferir sempre página/Instagram do cliente; programação de horário desativada se não pedida; usar modelo de mensagem salvo (avisar se não houver um adequado); Meta pode reanexar mídia relacionada sozinha.
- 27.11.26 — Revisão final obrigatória (segunda passada em tudo, pois a Meta reativa opções sozinha); catálogo sempre desconectado no criativo salvo aviso; checklist ampliado (mídia certa, copy, CTA, status).
- 27.11.26 — Conferir status ativo em campanha, conjunto e cada anúncio (duplicata vem pausada) antes de dizer que está no ar; reler interesses (ele pode ter adicionado); público de 8-10 mil p/ R$ 8,50/dia = ok.
- 27.11.26 — Conta sem histórico: perguntar gênero, idade, cidade/raio, orçamento, ABO/CBO, posicionamento, objetivo, interesses, identidade, criativos e datas antes de criar.
- 28.11.26 — Skill salva no GitHub (repositório privado erickgit1/km-meta-ads); subir lá a cada atualização.
