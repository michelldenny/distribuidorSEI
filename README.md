# Distribuição de Processos — Fiscalização da Penha

## 1. Teste rápido
Abra o index.html em um navegador moderno. A aplicação abre diretamente, sem tela de login, sem Firebase Authentication e sem cadastro de usuário. A configuração do projeto distribuidor-sei permanece incorporada. Para testar sem conexão, escolha Usar demonstração. Os registros fictícios ficam no navegador e não são migrados para o Firebase.

## 2. Firestore sem autenticação
Esta versão não utiliza o Firebase Authentication. Se as regras atuais exigirem autenticação, a conexão será negada e a aplicação mostrará a opção de tentar novamente ou usar a demonstração.

**Atenção:** um aplicativo HTML que acessa diretamente o Firestore sem autenticação não oferece controle de acesso aos registros. Regras abertas permitem que terceiros leiam ou alterem os dados permitidos. Não utilize esse modo com dados reais da Subprefeitura.

Para homologação com dados fictícios, em projeto de teste separado:
1. Habilite o Cloud Firestore.
2. Em Firestore Database > Regras, utilize apenas nesse ambiente o conteúdo de firestore.rules. Essas regras expiram em 21/01/2027 UTC, limitam as coleções acessíveis, mas não identificam ou autorizam usuários.
3. Se o projeto de teste for outro, cole seu objeto público firebaseConfig em Configurações e clique em Salvar e conectar.
4. Abra o aplicativo. Não é necessário criar usuário nem habilitar Authentication.

O arquivo firestore.producao.rules preserva as regras anteriores, com acesso restrito por UID; ele não permite acesso direto por esta versão sem autenticação. Para uso institucional sem tela de login, recomendo autenticação transparente via identidade institucional ou backend acessível exclusivamente pela rede autorizada, com credenciais mantidas no servidor e revisão pela TI. Não publique regras de teste em uma base real.

O Firebase SDK é carregado da CDN oficial. O leitor Excel vem da CDN do SheetJS; CSV também funciona sem esse leitor. A aplicação usa uma revisão global em transações para evitar sobrescritas entre sessões. Após salvar, atualiza a memória local apenas com as operações confirmadas, evitando baixar toda a base novamente. Ao retornar à janela, verifica a revisão remota e recarrega somente quando necessário. O leitor Excel carrega sob demanda.

## 3. Importação
Use XLSX, XLS ou CSV. Selecione a aba. Cabeçalhos reconhecidos: Nº PROCESSO, ENDEREÇO, SQL, ATRIBUÍDO A, ASSUNTO, OBS, DATA ATRIBUIÇÃO (ou ATRIBUÍDO EM...), DATA ENTRADA (opcional). Um modelo CSV pode ser baixado dentro do app.

Preserve SQL como texto no Excel, evitando perda de zeros iniciais. Números de processo já cadastrados são ignorados, inclusive repetidos na mesma planilha. Fiscais novos encontrados durante a importação ficam indisponíveis até revisão. Nomes são comparados sem acentuação ou diferença de caixa; revise abreviações/variações antes de importar para evitar cadastros duplicados. Atribuições históricas sem data válida permanecem sem data. A importação é efetuada em lotes e pode ser parcial se ocorrer uma falha de conexão; a reimportação ignora registros já gravados. O histórico identifica as atribuições importadas.

## 4. Distribuição
O algoritmo usa a ordenação por setor, quadra e lote do SQL (formato 000.000.0000-0) e escolhe pontos de corte que priorizam separar regiões diferentes. Processos sem SQL válido são ordenados pela rua. Não há geocodificação ou cálculo de distância/rota. Só processos sem atribuição entram na rodada, com até 350 por vez. Os fiscais ativos recebem quantidades que diferem no máximo em uma unidade, ou um processo para cada fiscal selecionado quando há menos processos que fiscais. Na escolha de quem recebe a unidade excedente ou participa de um lote pequeno, o sistema prioriza menor quantidade atribuída no histórico da base. O usuário pode alterar livremente a prévia, inclusive desfazendo o equilíbrio. A confirmação grava atribuições e histórico; as atribuições anteriores não são redistribuídas automaticamente. O bloqueio de fiscal preserva os processos já atribuídos. O bloqueio e desbloqueio são feitos diretamente pelos ícones da lista, sem motivo obrigatório. Fiscais são ordenados numericamente pelo RF; os sem RF aparecem no fim. A aplicação usa a fonte Plus Jakarta Sans, com fallback do sistema se o navegador estiver sem internet.

## 5. Observações
- A aplicação exporta a lista filtrada para CSV.
- Os indicadores de total atribuídos contam processos presentes na base, não medem produtividade nem conclusão de vistorias.
- A exclusão de um processo não apaga o registro das rodadas anteriores.
- A configuração do projeto distribuidor-sei está incorporada. Nenhuma regra do projeto real foi modificada pelo assistente; a conexão remota sem autenticação ainda não foi validada. Valide autenticação, autorização e operações com um projeto de homologação antes de usar dados reais.
