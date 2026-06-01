# Atividade-01-da-disciplina-Dev-Web-FrontEnd
# Plataforma de Sacolas Personalizadas

> **Componente Curricular:** Dev Web FrontEnd / Atividade 01
> **Discente:** Pedro Henrique Ribeiro de Lima
> **Matrícula:** 20250051794
> **Instituição:** UFRN


## 1. Descrição Geral
O Plataforma de Sacolas Personalizadas é uma aplicação web interativa voltada para facilitação e automoção do processo de escolha, personalização e fechamento de pedidos de embalagens. Desenvolvido inicialmente para atender às necessidades de demanda sob medida da empresa **AF Sacolas**, porém, permitindo sua comercialização futura para outras indústrias do segmento.

A aplicação resolve o problema crônico de atrito comercial e lentidão no atendimento para realização dos pedidos. Ao unificar um simulador de especificações técnicas com um formato de orçamentos automatizado, a plataforma tende à acelerar o ciclo de vendas e otimiza a logística desde o pagamento via Pix (QRCode) até o agendamento da entrega.

## 2. Público-alvo & Personas
O público-alvo é composto por lojistas, marcas de roupas, donos de delivery e microempreendedores que necessitam de embalagens personalizadas.

* **Persona: AF Sacolas**
  * **Perfil & Contexto:** A empresa em estado de expansão, procura uma forma de mais rápida e organizada de seus clientes realizarem seus pedidos e orçamentos. 
  * **Dor Principal:** Frustração dos clientes com a lentidão do atendimento devido a alta demanda de pedidos. Perde horas esperando orçamentos e, por vezes, recebe produtos cujas cores ou formatos não condizem com o esperado devido à falta de uma prévia visual.

## 3. Listagem de Funcionalidades

### Funcionalidades Obrigatórias

* **MUST-01 // Cadastro e autenticação de alientes**
* *História:* Como visitante, eu quero criar uma conta com e-mail e senha para salvar meus dados e consultar meus pedidos futuros.*
* *Critérios de Aceitação:*
    * Validação de formato de e-mail e força de senha no lado do cliente.
    * Feedback visual de erro abaixo do campo correspondente.
    * Redirecionamento automático para a rota `/home` após o sucesso.

* **MUST-02 // Simulador interativo e escolha de modelo**
* *História:* Como cliente logado, eu quero selecionar o modelo da sacola (boca de palhaço ou papel) e o tipo de alça para iniciar a customização.
* *Critérios de Aceitação:*
    * Opção de escolha de alça só se torna visível se o modelo selecionado for "Papel".
    * Atualização imediata dos parâmetros estruturais no estado da aplicação.

* **MUST-03 // Customização de cores e upload de logotipo**
* *História:* Como cliente logado, eu quero escolher as cores da sacola, da logo e fazer o upload da imagem da minha marca.
* *Critérios de Aceitação:*
    * Limitação de upload para arquivos válidos (PNG/JPEG) com tamanho máximo de 5MB.
    * Aplicação imediata das cores selecionadas na paleta como fundo do esboço da sacola.

* **MUST-04 // Visualização do esboço e geração de orçamento**
* *História:* Como cliente logado, eu quero visualizar uma prévia gráfica em tempo real e o valor do orçamento baseado nas minhas escolhas.
* *Critérios de Aceitação:*
    * Renderização de um modelo 2D centralizado com a sobreposição da logo sobre o fundo colorido.
    * Cálculo automático do valor total do lote em função da quantidade e do modelo, sem recarga de página.

* **MUST-05 // Fechamento de pedido e pagamento via QRCode**
* *História:* Como cliente logado, eu quero finalizar o meu pedido e visualizar o QRCode do Pix para efetuar o pagamento.
* *Critérios de Aceitação:*
    * Exibição de tela de resumo com todas as especificações técnicas, quantidade e valor final.
    * Apresentação de modal contendo o QRCode e o botão "Copiar Código Pix".

* **MUST-06 // Painel de acompanhamento e agendamento**
* *História:* Como cliente logado, eu quero acessar uma área de pedidos cadastrados para acompanhar o status e a data agendada.
* *Critérios de Aceitação:*
    * Listagem em formato de cards de todos os orçamentos e pedidos efetuados.
    * Exibição clara do status (Pendente, Pago, Em Produção, Agendado) e data prevista.

### Funcionalidades Desejáveis (NICE HAVE)

* **NICE-01 // Sistema de alternância de tema (Dark Mode)**
  * *História:* Como usuário da plataforma, alternar entre os temas claro e escuro para melhorar o conforto visual.
  * *Critérios de Aceitação:*
    * Persistência do tema escolhido no `localStorage`.
    * Mudança instantânea das variáveis globais de estilo sem quebra de contraste.

* **NICE-02 // Seção expandida de portfólio**
  * *História:* Como visitante ou cliente, visualizar uma galeria de trabalhos já realizados pela empresa para avaliar a qualidade real.
  * *Critérios de Aceitação:*
    * Filtros por categoria de material (Papel / Plástico) na tela de exibição.
    * Efeito de zoom ou abertura em modal ao clicar na imagem do produto real.

* **NICE-03 // Área de avaliações e depoimentos**
  * *História:* Como cliente que já concluiu uma compra, deixar uma nota em estrelas e um comentário.
  * *Critérios de Aceitação:*
    * Habilitação do formulário estritamente para pedidos com status "Entregue".
    * Cálculo automático e exibição da média de estrelas na página pública.

## 4. Mapa do Site

/ 
# Landing Page
├── /login
├── /cadastro
├── /simulador
│   └── /checkout (QRCode Pix)
├── /pedidos
│   └── /detalhes/:id
└── /perfil

## 5. Stack Técnica
* **Biblioteca Core:** React (v18+) utilizando Functional Components e Hooks.
* **Roteamento:** React Router para tratamento de rotas públicas e privadas.
* **Estilização:** Tailwind CSS para design responsivo e gerenciamento simplificado de temas dinâmicos.

## 6. Fontes de Dados
* **Mock Data & Local Storage:** Dados de portfólio e tabelas de preço consumidos de JSONs locais. Estado de tema e sessões mockadas persistidos.
* **Persistência Final:** Integração com Firebase (Authentication para login, Cloud Firestore para os documentos de pedidos/avaliações e Firebase Storage para os logotipos em imagem).

## 7. Riscos e Mitigações
* **Risco 1: Upload de arquivos de logotipo inválidos ou pesados.**
  * *Mitigação:* Validação rigorosa do `MIME type` no input e uso da API `FileReader` para validar o carregamento prévio da imagem.
* **Risco 2: Complexidade ao aplicar o sistema para outras empresas.**
  * *Mitigação:* Centralização dos tokens de design em um arquivo de propriedades de ambiente usando Tailwind CSS, permitindo a reestilização completa mudando apenas variáveis globais.

## 8. Cronograma Pessoal
* **Semana 01:** Setup do projeto, configuração do Tailwind, rotas base e Landing Page institucional.
* **Semana 02:** Telas de autenticação (Login/Cadastro) e tratamento de feedbacks visuais.
* **Semana 03:** Tela do Simulador Interativo, seletores de modelos e lógica condicional de alças.
* **Semana 04:** Lógica de upload do logotipo, leitura de arquivos e renderização do contêiner de preview.
* **Semana 05:** Motor matemático de precificação responsiva e tela de checkout com resumo e PIX.
