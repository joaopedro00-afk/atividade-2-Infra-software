# Atividade individual 2: Mensageria (Rota Vital)

Infraestrutura de Software · ADS · CESAR School · 2026.2

## Caminho escolhido

**Caminho A: ElasticMQ local** (fila compatível com a API do Amazon SQS, rodando em Docker, sem conta em provedor).

## Como rodar

Pré-requisitos: Docker, AWS CLI v2, Python 3.12 e `pip install boto3`.

```bash
# Terminal 1: sobe a fila (deixar rodando)
docker run --rm -p 9324:9324 softwaremill/elasticmq-native

# Terminal 2: cria a fila "guias" com visibility timeout de 15 s
bash criar_fila.sh

# Terminal 3: um consumidor
python consumidor.py

# Terminal 4: o produtor (20 pedidos válidos + 1 inválido)
python produtor.py
```

Para o Passo 5.2, abra dois terminais com `python consumidor.py` (cada um imprime o seu PID) e rode o produtor de novo.

Opcional (DLQ): `bash criar_dlq.sh` recria a fila `guias` com `maxReceiveCount=3` apontando para `guias-dlq`.

No Windows, use Git Bash ou WSL.

Para gerar os logs de texto das evidências de uma vez (com o ElasticMQ no ar): `bash gerar_evidencias.sh` (leva ~2 min; salva em `evidencias/`).

## Estrutura

- `consumidor.py`: recebe, processa e só então apaga a mensagem.
- `produtor.py`: publica 20 pedidos válidos e 1 inválido.
- `criar_fila.sh` / `criar_dlq.sh`: criação da fila (e da DLQ opcional).
- `gerar_evidencias.sh`: roda o Passo 5 completo e salva os logs em `evidencias/`.
- `evidencias/`: logs e prints dos comandos e das saídas.

## Resultados observados

> PREENCHER com o que você viu na SUA execução (Passo 5):
> 1. Com um consumidor: as 20 guias foram geradas? A mensagem inválida reapareceu a cada 15 s? Qual foi o `ApproximateReceiveCount` em cada tentativa?
> 2. Com dois consumidores: como as mensagens se dividiram (quantas para cada PID)? A ordem foi mantida?

## Respostas às perguntas

> Rascunho de apoio. A atividade pede respostas com as suas palavras e você pode ser chamado a explicá-las em sala: leia, confira com o que viu na execução e reescreva do seu jeito.

**1. Por que o consumidor só apaga a mensagem depois de processar? E se apagasse antes?**
A exclusão é a confirmação de que o trabalho terminou. Se o consumidor apagar antes de processar e cair no meio (erro, queda do processo), a mensagem já não está mais na fila e a guia nunca seria gerada: o pedido se perde em silêncio. Apagando depois, uma falha deixa a mensagem na fila, e ela reaparece quando o visibility timeout termina, para ser tentada de novo.

**2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida?**
> Complete com a sua observação (quantas mensagens cada PID processou e se as guias saíram em ordem).

Em geral, os consumidores competem pela mesma fila e cada mensagem vai para apenas um deles, então o trabalho é dividido. Sobre ordem: a documentação do SQS diz que as filas padrão oferecem ordenação "best-effort", ou seja, a ordem de entrega pode não ser a de envio. Só as filas FIFO garantem a ordem. Além disso, com dois consumidores processando em paralelo, a ordem das saídas no terminal já mistura naturalmente.

**3. Entrega "pelo menos uma vez": o que isso exige do consumidor? Como torná-lo idempotente?**
A mesma mensagem pode ser entregue mais de uma vez (por exemplo, se o processamento passa do visibility timeout, ou por duplicação interna do serviço). Então processar duas vezes não pode gerar duas guias nem efeitos duplicados: o consumidor precisa ser idempotente. Uma forma: usar o `requisicaoId` como chave de idempotência. Antes de gerar a guia, verificar (em um banco, com restrição de unicidade ou um `INSERT ... ON CONFLICT DO NOTHING`) se já existe guia para aquele `requisicaoId`; se existir, apenas apagar a mensagem sem gerar de novo. Assim, repetir a mensagem produz o mesmo resultado final.

**4. Visibility timeout e DLQ**
Quando o consumidor recebe uma mensagem, ela não é removida: fica invisível para os outros consumidores durante o visibility timeout (15 s aqui). Se não for apagada nesse prazo, volta a ficar visível. Foi o que se viu com a mensagem inválida: ela falhou, não foi apagada e reapareceu a cada ~15 s com o `ApproximateReceiveCount` aumentando (1, 2, 3...). Sem limite, ela ficaria voltando para sempre. A DLQ (fila de mensagens mortas) resolve isso: depois de `maxReceiveCount` tentativas, a mensagem é movida para outra fila, onde pode ser inspecionada e tratada sem travar nem poluir a fila principal.

**5. Rota Vital: hospital chamando a emissão de guia direto (síncrono) vs. via fila (assíncrono)**
No modelo síncrono, o hospital espera a resposta: ganha confirmação imediata e fluxo simples, mas fica acoplado ao serviço de guias. Se ele estiver lento ou fora do ar, o hospital trava ou falha, e picos de demanda sobrecarregam o serviço. Com a fila, o hospital só publica o pedido e segue: ganha desacoplamento, absorção de picos, escalabilidade (mais consumidores) e tolerância a falhas (a mensagem espera e é reprocessada). Perde-se a resposta imediata (a guia sai depois, é preciso consultar o resultado ou ser notificado), a ordem não é garantida em fila padrão, é preciso lidar com duplicatas (idempotência) e com mensagens que falham (DLQ), e o sistema fica mais difícil de depurar.

## Uso de IA

> Ajuste para refletir o que realmente aconteceu.

- **Ferramenta:** Claude (Anthropic).
- **Finalidade:** geração do código base (produtor/consumidor, scripts de criação da fila) a partir do enunciado, e rascunho do README e das respostas.
- **Como validei:** executei o código na minha máquina com ElasticMQ, conferi a saída dos consumidores e a reentrega da mensagem inválida, tirei os prints em `evidencias/` e revisei/reescrevi as respostas com base no que observei e na documentação do SQS.

(Declaração conforme PO-CESAR-021.)
