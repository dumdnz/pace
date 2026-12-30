# PACE

Aplicativo web/PWA para criar metas personalizadas de corrida e registrar atividades manualmente.

## Recursos
- Metas por distância, período livre, quantidade de corridas e frequência semanal.
- Registro manual de distância, data, duração e observações.
- Progresso automático, calendário semanal e histórico.
- Dados locais no navegador, sem conta ou backend.
- Exportação de backup JSON e suporte básico offline.

## Executar
Abra `index.html` em um servidor estático. O projeto não exige build nem dependências.

## Safari no iPhone
Publique em HTTPS e use Compartilhar → Adicionar à Tela de Início. Os dados permanecem no armazenamento local do Safari/PWA neste dispositivo. Faça backups periódicos.

## Limitação
A versão web não acessa diretamente o Apple Health/HealthKit. As corridas são inseridas manualmente.
