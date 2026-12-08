# Adrian AI Studio — iPhone

## Publicação gratuita

Este painel estático não substitui o aplicativo Next.js original. Não requer Node, API key nem servidor de inferência. Em Settings > Pages, escolha Deploy from a branch, selecione a branch `main` (após merge) ou `adrian-mobile-free` (para testar), pasta `/docs`, e Save. Aguarde a confirmação de publicação do próprio GitHub. O endereço será informado em Settings > Pages. Não coloque segredos no repositório público.

## Recursos

- Prompt builder: funciona sem modelo de IA; copie o texto para ChatGPT ou Draw Things.
- Draw Things: app iOS externo com geração local, sujeito a compatibilidade, armazenamento e termos. Nuvem opcional pode cobrar.
- Foto: inferência experimental via Transformers.js/WASM, baixando pesos públicos do Hugging Face. Nenhuma API de inferência é chamada. MODNet é específico para retratos; descrição em inglês. O navegador pode falhar por memória, suporte ou rede. Verificar licenças dos modelos antes de uso comercial.
- Voz: síntese de fala do navegador; não é clonagem de voz ou exportação de áudio.
- Vídeo: não há geração de vídeo própria neste painel. Links externos podem ter limites e custos.

## Teste no Safari

Abra o endereço publicado; verifique o compositor e a cópia de prompt; teste voz; selecione uma foto pequena não sensível e teste cada modelo separadamente em Wi-Fi. Confirme o PNG. Se falhar, registre a mensagem exibida. A publicação e o teste real em iPhone não foram verificados durante a criação do código.

## ChatGPT

O acesso ao repositório permite ler e editar o código; não concede execução automática de modelos no iPhone. O painel inclui link para ChatGPT e cópia de prompt, não integração MCP nem API OpenAI. Nenhuma chave deve ser colocada em JavaScript público. A versão web original depende de MuAPI para inferência; não se deve presumir que modelos listados sejam gratuitos.
