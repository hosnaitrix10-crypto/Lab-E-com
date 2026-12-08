# PromptLab Commerce

## Objetivo

Criar um painel em que o usuário envia somente a imagem do produto ou objeto e o nome como aparece na TikTok Shop. O sistema analisa o que está na imagem, identifica atributos positivos, categoria, público mais provável, ambiente, luz, movimentos e formato de vídeo. Depois entrega prompts ultra-realistas para imagem e vídeo, três falas prontas e uma campanha salva na Biblioteca.

## Regras do gerador

A imagem de referência pode estar sem fundo. O PromptLab deve preservar a identidade visual do objeto e escolher o ambiente mais coerente com seu uso. O prompt de imagem deve pedir resultado ultra-realista, com materiais, textura, sombra, reflexos e proporções fiéis, sem texto ou logotipo inventado.

O prompt de vídeo reaproveita a direção da imagem e acrescenta movimento, ritmo, enquadramento, luz e comportamento de câmera adequados. A primeira duração padrão é 8 segundos, compatível com o fluxo gratuito do Flow. Outras durações ficam disponíveis como alternativas. O formato pode ser escolhido automaticamente pela IA ou manualmente entre UGC, POV, demonstração e unboxing.

A análise também estima público feminino, masculino ou misto. Quando o modo automático estiver marcado, esse dado entra na direção e no roteiro. Cada vídeo recebe três falas em português. O prompt final inclui o marcador `[COLE AQUI O PROMPT DA FALA EM PORTUGUÊS]` exatamente no ponto em que a fala deve ser inserida.

As tendências de vídeo devem ser tratadas como uma camada de atualização separada. Em produção, ela consultará fontes recentes e aprovadas, registrará data da consulta e usará apenas padrões de formato, ritmo e enquadramento. Ela não deve copiar conteúdo de criadores nem afirmar que uma tendência é atual sem data de atualização.

## Implementação

A primeira entrega usa React, Tailwind e o servidor Express/tRPC já preparados pelo template web-db-user. A interface agora simula o fluxo completo com uma entrada de imagem e nome, escolha automática de formato, público, duração e CTA. A camada de domínio deve depois conectar análise multimodal, tendências, armazenamento privado, persistência em Drizzle e o roteador de provedores.

Chaves externas nunca irão para o navegador. Elas serão armazenadas como segredos no backend, com status, prioridade, cota aproximada e motivo da última troca. O roteador usa apenas contas autorizadas, aplica cooldown em rate limit e passa para a próxima conta disponível. Ele não cria contas nem tenta contornar limites de uso.

## Estrutura principal

- `client/src/pages/Home.tsx`: painel, entrada mínima, resultados, histórico e contas.
- `client/src/index.css`: sistema visual do painel.
- `server/routers.ts`: futuras procedures de análise, tendências, histórico e provedores.
- `server/db.ts` e `drizzle/schema.ts`: persistência de campanhas, análises, versões copiáveis e referências de segredos.
- `client/public/manus-routes.json`: manifesto de rotas.

## Design

A direção escolhida é uma oficina editorial contemporânea: fundo marfim, azul cobalto como cor proprietária, coral para CTA e cartões com aparência de ficha de trabalho. O layout mantém o formulário estreito à esquerda e resultados detalhados à direita. Manrope organiza títulos e IBM Plex Mono identifica estados, versões e metadados.
