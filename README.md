# SysLink

SysLink é um utilitário nativo de desktop moderno, ultraleve e de alto desempenho desenvolvido pela **MProgram Corp.** com o objetivo de gerenciar visualmente, criar e realizar migrações transparentes de **Junções de Diretório (NTFS Junctions)** e **Links Simbólicos (Symlinks)** no Windows. Permitindo liberar espaço em discos primários e SSDs ao transferir pastas volumosas (jogos, bibliotecas, máquinas virtuais e caches) para outras unidades sem quebrar o sistema operacional ou caminhos de aplicativos.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit recomendados). *(Obs: Em outras versões do Windows, o SysLink não foi testado!)*
- **Sistema de Arquivos**: NTFS (necessário para suporte a Reparse Points, Junções e Links Simbólicos).
- **Permissões**: O aplicativo roda como processo de usuário comum, sem necessidade de privilégios de Administrador.

O SysLink é um executável nativo em C++20, livre de dependências pesadas e pronto para uso imediato sem necessidade de instalador.

---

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

---

## Como usar

1. Faça o download do [SysLink v1.1.0](https://github.com/MProgramCorp/SysLink/releases/tag/v1.1.0) (versão mais recente).
2. Execute o arquivo `SysLink.exe` (não requer instalação).
3. Na aba **Novo Link & Migração**:
   - Arraste ou selecione a pasta de origem que deseja mover (ex: `C:\Jogos\JogoPesado`).
   - Selecione (ou arraste diretamente para o campo) a pasta de destino no disco com espaço livre (ex: `D:\Migracoes\JogoPesado`).
   - Clique em **Iniciar Migração**.
4. Acompanhe a barra de progresso em tempo real até a conclusão. Se algum programa estiver bloqueando arquivos, use **Aguardar Fechar e Migrar Automaticamente**.
5. Acesse a aba **Banco de Links** a qualquer momento para auditar integridade e tamanho real, alternar **Perfis**, relinkar discos externos ou desfazer vínculos com segurança.

---

## Contribuição

Contribuições para o projeto são sempre bem-vindas! Se você tiver alguma sugestão, melhoria ou encontrar algum problema:
1. Abra uma **Issue** relatando o caso ou propondo uma nova ferramenta.
2. Envie um **Pull Request** com suas alterações.

---

## Contato

- **Suporte**: [suporte@mprogram.com.br](mailto:suporte@mprogram.com.br)
- **Sugestões e Contato Geral**: [contato@mprogram.com.br](mailto:contato@mprogram.com.br)
- **Organização GitHub**: [MProgramCorp](https://github.com/MProgramCorp)

---

## Licença

Veja o arquivo [LICENSE.md](LICENSE.md) para os termos de uso do software.

## Notas de Lançamento

Veja o arquivo [RELEASES.md](RELEASES.md) para o histórico completo de versões e notas de lançamento do SysLink.

---

Agradecemos pelo seu apoio contínuo ao **SysLink**. Estamos comprometidos em oferecer a melhor experiência possível. Entre em contato conosco para sugestões ou feedback.
