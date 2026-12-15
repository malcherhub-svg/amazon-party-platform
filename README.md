# AMAZON PARTY — plataforma de eventos

Site responsivo em português com calendário de festas, notícias, painel protegido, pedidos, ingressos com QR Code e integração opcional ao Mercado Pago.

## Requisitos e execução local

- Node.js 22.5 ou superior (usa o módulo SQLite nativo `node:sqlite`).
- Na pasta do projeto, execute `npm install` e depois `npm start`.
- Abra `http://localhost:3000`. O painel fica em `http://localhost:3000/admin`.
- Sem credenciais, a compra é **demonstração**: ela registra um pedido, não cobra e não gera ingresso válido.

O banco SQLite é criado em `data/amazon-party.db`. Faça backup desse arquivo. As imagens enviadas pelo painel ficam em `public/uploads/`, que também precisa de armazenamento persistente. Os eventos e notícias iniciais são dados de exemplo e podem ser gerenciados pelo painel.

## Acesso administrativo

Copie `.env.example` para `.env` e configure `ADMIN_USER`, `ADMIN_PASSWORD` e `SESSION_SECRET` com valores fortes e exclusivos. O valor padrão `admin` / `change-this-before-publishing` é somente para desenvolvimento e precisa ser alterado antes de expor o painel à internet. A sessão usa cookie HttpOnly, SameSite=Lax, expira após oito horas e guarda no banco somente o hash HMAC do token.

O processo Node não carrega `.env` automaticamente. Para desenvolvimento, carregue as variáveis no shell antes de `npm start` (por exemplo, PowerShell: `$env:ADMIN_PASSWORD='uma-senha-forte'; $env:SESSION_SECRET='um-segredo-aleatorio-longo'; npm start`). Em produção use o gerenciador de segredos do provedor.

## Mercado Pago

1. Configure `BASE_URL` com a URL pública HTTPS do site.
2. Configure `MP_ACCESS_TOKEN` (credencial de teste no sandbox, produção somente ao publicar) e `MP_WEBHOOK_SECRET` nas variáveis secretas do servidor.
3. Cadastre `${BASE_URL}/api/webhook/mercadopago` como URL de notificação de pagamentos e use o segredo de assinatura informado pelo Mercado Pago.
4. Faça uma compra sandbox completa e confirme que o webhook está acessível publicamente por HTTPS antes de habilitar credenciais de produção.

O servidor cria preferências de checkout com chave de idempotência, consulta o pagamento no provedor e só emite ingresso após webhook autenticado. Não recebe nem armazena dados do cartão. Estoque reservado durante o checkout é devolvido quando o pagamento é recusado/cancelado. Integração depende da configuração externa e não pode ser considerada operacional até validar credenciais, URL HTTPS e notificações no painel Mercado Pago.

## Publicação

Use um host Node.js com suporte a Node 22.5+, armazenamento persistente para `data/`, HTTPS, variáveis secretas e backups. Defina `PORT`, `BASE_URL`, `ADMIN_USER`, `ADMIN_PASSWORD`, `SESSION_SECRET`, `MP_ACCESS_TOKEN` e `MP_WEBHOOK_SECRET`. Restrinja o acesso operacional ao painel, monitore webhooks e faça backup antes das atualizações.

SQLite é adequado para uma implantação pequena em uma única instância com volume moderado. Para alta concorrência ou múltiplas instâncias, migre estoque, pedidos, sessões e validação de ingressos para PostgreSQL com transações e bloqueio atômico; não compartilhe o arquivo SQLite entre servidores.

## Observações

- Os eventos e imagens são conteúdo demonstrativo substituível no banco/painel. Ao cadastrar uma festa, a imagem pode ser escolhida no dispositivo (JPG, PNG ou WebP, até 5 MB). Os links de fotografia existentes carregam imagens hospedadas no Unsplash; substitua por material oficial autorizado da empresa.
- A agenda completa fica em `/festas`, com filtros para próximas, em destaque, anteriores e todas as festas.
- O QR contém uma URL de validação e cada ingresso tem um UUID. A validação exige login de administrador e marca o ingresso como usado.
- O painel permite criar, editar e remover notícias e eventos. Para preservar vendas feitas, a edição do evento mantém os lotes já cadastrados; nome/preço/quantidade do lote são definidos ao criar o evento. Contas administrativas individuais, permissões por função, recuperação de senha e gestão de imagem por upload ainda não fazem parte desta primeira versão.
- O ingresso fica disponível na página de retorno após a confirmação do pagamento. Envio por e-mail e uma área de conta com histórico de pedidos precisam de integração de e-mail/autenticação adicional e ainda não estão configurados.
- As referências visuais e o arquivo da logo oficial não estavam presentes na pasta de trabalho. O site usa um lettering provisório e imagens demonstrativas; substitua-os por arquivos oficiais da AMAZON PARTY antes da publicação.
- Antes de uma venda pública, configure domínio e HTTPS, segredos fortes, credenciais oficiais, políticas de privacidade/termos e faça a validação de ponta a ponta no ambiente sandbox do provedor.
