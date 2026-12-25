# Releases

## [Versão 1.1.0](https://github.com/MProgramCorp/SysLink/releases/tag/v1.1.0)
*Versão mais recente do SysLink*

### Interface (UI/UX)

- **Drag & Drop Inteligente**: Arraste pastas diretamente do Windows Explorer para preencher a **Origem** ou solte sobre o campo de **Destino**.
- **Configurações**: Novo painel para ativar ou desativar ícone na bandeja, minimização ao fechar e notificações de discos externos.

### Bandeja e Vínculos NTFS

- **Symlink Switcher (Perfis por Vínculo)**: Cadastre múltiplos destinos para um mesmo vínculo e alterne entre eles de forma atômica pela interface ou pela bandeja do sistema.
- **Segundo Plano**: Ícone residente na bandeja com menu rápido para abrir o app, verificar vínculos, trocar perfis e recuperação automática caso o Explorer reinicie.
- **Detecção de Discos Externos**: Monitoramento em tempo real de volumes externos pelo número de serial, alertando desconexões e mudanças de letra com botão **Relinkar Todos**.
- **Espera Automática por Desbloqueio**: Detecção recursiva de processos bloqueando arquivos (com PID) e opção **Aguardar Fechar e Migrar Automaticamente**.
- **Recuperação de Operação Interrompida**: Journal das fases da migração com recuperação automática ao reabrir o app em caso de encerramento inesperado.

### Correções e Melhorias

- **Recuperação Segura (`StagingCreated`)**: Preserva o destino caso o reparse point já tenha sido criado antes da atualização do journal.
- **Serial de Volume em Links Legados**: Persistência automática de metadados em `profiles.json` para vínculos migrados da `v1.0.0`.
- **Primeiro Perfil sem Reescrita**: Cadastro inicial do perfil `"Padrão"` sem reescrever desnecessariamente o vínculo no disco.
- **Suporte Unicode no `--source`**: Leitura correta de caminhos com acentos e espaços via menu de contexto.
- **Atualização de Tamanhos**: Recálculo automático do tamanho exibido após troca de perfil ou relink.
- **Dependências Gráficas**: Atualização do Dear ImGui para 1.93.2 WIP e pré-carregamento do WARP 1.0.23.

## Funcionalidades

### Interface e Experiência do Usuário (UI/UX)
- **Arrastar e Soltar (Drag & Drop)**: Arraste pastas diretamente do Windows Explorer para preencher automaticamente a **Origem** (e o nome identificador) ou solte diretamente sobre o campo de **Destino**.

### Assistente de Migração
- **Migração Transparente e Segura**: Copia integralmente o conteúdo da pasta pesada para o disco secundário e substitui a pasta original por uma junção NTFS idêntica.
- **Validação e Varredura**: Contagem precisa de arquivos, subpastas e tamanho total, com checagem em tempo real de espaço livre no disco de destino e margem de segurança.
- **Motor de Cópia com Rollback e Recuperação**: Cópia byte-a-byte com reversão automática em caso de cancelamento ou falha de disco, além de registro de operação pendente para recuperação segura caso o app seja interrompido inesperadamente.

### Gerenciador Central de Vínculos (Banco de Links)
- **Monitoramento Contínuo de Saúde e Tamanho**: Varredura automática ao iniciar para diagnosticar o estado de cada link (`● Íntegro`, `● Ausente`, `● Rompido`) e cálculo do tamanho real ocupado em disco.
- **Symlink Switcher (Perfis por Vínculo)**: Cadastre múltiplos destinos para o mesmo vínculo (ex.: `Mods_Leve`, `Mods_Full`) e alterne entre eles instantaneamente pela interface ou pela bandeja do sistema.
- **Navegação e Ações Rápidas**: Botões dedicados para abrir instantaneamente o local de **Origem** no Explorer, a pasta real de **Destino**, gerenciar **Perfis** ou iniciar a **Desvinculação**.
- **Assistente de Desvinculação Segura (Safe Unlink)**: Escolha flexível entre remover apenas o vínculo NTFS (mantendo todos os arquivos no destino) ou retornar todos os arquivos para a pasta de origem original antes de remover a junção.
- **Busca e Filtros Instantâneos**: Localize vínculos rapidamente por nome, caminho ou filtre apenas vínculos que apresentem alertas de integridade.

### Armazenamento e Shell do Windows
- **Detecção de Discos Externos**: Alerta quando uma unidade externa é desconectada ou muda de letra (identificação pelo serial do volume), oferecendo relink rápido com um clique.
- **Persistência Transparente no Perfil do Usuário**: Salva o histórico de links, perfis e configurações em `%LocalAppData%\SysLink\storage\`, mantendo rotação automática dos últimos 20 backups diários na subpasta `backups/`.
- **Menu de Contexto do Windows Explorer**: Ativação com um clique no painel de configurações para registrar a opção **"Mover e Criar Link com SysLink"** diretamente no botão direito do Windows Explorer.

## Verificação de Integridade & Segurança

- **Arquivo:** `SysLink.exe`
- **SHA-256:** `8a2da94c01e19bbbbb4af0bdf1942698ef88660bfe0a97f330cc84636c6fffee`
- **Análise VirusTotal:** [Ver relatório completo no VirusTotal](https://www.virustotal.com/gui/file/8a2da94c01e19bbbbb4af0bdf1942698ef88660bfe0a97f330cc84636c6fffee)

Agradecemos pelo seu apoio contínuo ao SysLink. Sua opinião é fundamental para nós. Se você tiver alguma dúvida, sugestão ou encontrar algum problema nesta versão, entre em contato ou abra uma issue no repositório. Estamos empenhados em proporcionar a melhor experiência possível aos nossos usuários.

## [Versão 1.0.0](https://github.com/MProgramCorp/SysLink/releases/tag/v1.0.0)

### Interface (UI/UX)

- **Arrastar e Soltar (Drag & Drop)**: Suporte completo para arrastar pastas de qualquer janela do Windows Explorer diretamente para o assistente de migração.

### Motor de Migração e Vínculos NTFS

- **Migração Transparente**: Transferência segura de pastas pesadas para unidades secundárias substituindo o caminho original por um ponto de junção NTFS de forma transparente para o Windows.
- **Motor de Cópia com Rollback Automático**: Cópia byte-a-byte e reversão de arquivos em caso de cancelamento ou falha.
- **Persistência Transparente em %LocalAppData%**: Banco de dados seguro gravado atomicamente em disco com cópias de segurança automáticas e rotação dos últimos 20 backups diários.

## Funcionalidades:

- **Migração Transparente de Pastas**: Transfira jogos e pastas pesadas para outros discos sem quebrar atalhos ou programas.
- **Junções de Diretório (NTFS Junctions)**: Criação de vínculos em baixo nível no sistema de arquivos NTFS.
- **Links Simbólicos (Symlinks)**: Suporte nativo para criação de links simbólicos de diretórios.
- **Rollback**: Restauração integral dos dados caso a transferência seja cancelada pelo usuário ou interrompida.
- **Banco de Links Central**: Monitoramento e diagnóstico contínuo de saúde dos links (`[OK] Íntegro`, `[!] Ausente`, `[X] Rompido`).
- **Desvinculação Segura (Safe Unlink)**: Assistente para remover apenas o vínculo ou mover os arquivos de volta para a origem original.
- **Armazenamento no Perfil do Usuário**: Gravação limpa em `%LocalAppData%\SysLink\storage\links.json` sem necessidade de banco de dados externo.
- **Menu de Contexto do Windows**: Integração limpa no Registro para mover pastas clicando com o botão direito no Windows Explorer.

Agradecemos pelo seu apoio contínuo ao SysLink. Sua opinião é fundamental para nós. Se você tiver alguma dúvida, sugestão ou encontrar algum problema nesta versão, entre em contato ou abra uma issue no repositório. Estamos empenhados em proporcionar a melhor experiência possível aos nossos usuários.
