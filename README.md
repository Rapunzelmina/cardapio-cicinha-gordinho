# Cardápio da Cicinha & do Gordinho 🥑

Coleção de receitas fartas e de baixo custo pensadas para um casal que precisa controlar diabetes tipo 2, hipertensão, colesterol alto (dislipidemia) e sobrepeso — sem passar fome. O projeto existe em **duas implementações independentes**, construídas na mesma conversa de desenvolvimento, que compartilham o mesmo conteúdo nutricional mas foram feitas com tecnologias diferentes para dois usos diferentes.

| App | Pasta | Tecnologia | Uso pretendido |
|---|---|---|---|
| App para celular (PWA) | [`web-app-pwa/`](./web-app-pwa) | HTML + CSS (Tailwind) + JavaScript puro | Instalar na tela de início do celular, uso do dia a dia, offline |
| App Streamlit | [`streamlit-app/`](./streamlit-app) | Python + Streamlit | Rodar no computador, navegação com seletor/rádio, mais simples de editar em Python |

Um terceiro artefato, um protótipo genérico anterior (sem a personalização do casal), foi preservado em [`archive/prototipo-html-generico/`](./archive/prototipo-html-generico) — ver a seção [Histórico e arquivo](#histórico-e-arquivo).

---

## Objetivo do projeto

Ajudar um casal (perfis reais: 52 e 55 anos, 70kg e 72kg) a montar o cardápio da semana com receitas fartas, baratas e alinhadas às restrições médicas de diabetes tipo 2, hipertensão e colesterol alto, sem depender de planilhas ou anotações soltas.

## Problema que resolve

Pessoas com múltiplas restrições alimentares (diabetes + hipertensão + colesterol + necessidade de emagrecer) costumam achar difícil montar refeições que sejam ao mesmo tempo seguras, saborosas, fartas o suficiente para não sentir fome, e baratas. O projeto resolve isso com uma base de receitas já pensada para essas quatro restrições ao mesmo tempo, com porções, dicas nutricionais e trocas inteligentes de ingredientes prontas, além de lista de compras consolidada.

## Funcionamento

Ambos os apps funcionam **inteiramente no front-end / cliente**, sem backend, sem banco de dados e sem chamadas de rede a serviços próprios:

- As receitas ficam **hardcoded** (fixas no código-fonte) — um array de objetos JavaScript no app PWA e um dicionário Python no app Streamlit.
- O usuário filtra/navega pelas receitas e o app apenas re-renderiza a partir dos dados já carregados em memória.
- Não há login, não há persistência de dados do usuário além de configurações leves do navegador (ver [Limitações](#limitações-atuais)).

## Arquitetura / fluxo

### App PWA (`web-app-pwa/`)

```
index.html  ──carrega──▶ Tailwind CSS (CDN)
     │
     ├─ <script> inline com:
     │     • array `receitas` (47 itens)
     │     • array `dicas` (trocas inteligentes)
     │     • objeto `listaCompras`
     │     • funções de filtro, renderização de cards, modal de receita,
     │       calculadora de IMC e troca de abas
     │
     ├─ manifest.json  ──▶ define ícone, nome, cores e modo "standalone"
     │                     para permitir "Adicionar à tela de início"
     │
     └─ sw.js (Service Worker) ──▶ cacheia os arquivos estáticos na primeira
                                    visita para o app abrir offline depois
```

Fluxo de uma sessão típica: o usuário abre o link → o `index.html` carrega o Tailwind e executa o script inline → a lista de receitas é renderizada a partir do array `receitas` → o usuário aplica filtros (client-side, sem requisição alguma) → ao clicar em "Ver receita completa" um modal é populado dinamicamente com os dados daquele objeto de receita.

### App Streamlit (`streamlit-app/`)

```
cardapio_cicinha_gordinho.py
     │
     ├─ dicionário `banco_receitas` (35 receitas, agrupadas por refeição)
     ├─ imagem do casal embutida em base64 (decodificada com `base64`/`io`
     │  e exibida com `st.image`)
     ├─ st.selectbox  ──▶ escolhe a refeição (categoria)
     ├─ st.radio      ──▶ escolhe a receita dentro da categoria
     └─ st.markdown / st.columns / st.expander ──▶ exibem ingredientes,
        modo de preparo, porção, benefício e a lista de compras
```

Fluxo: o Streamlit reexecuta o script inteiro a cada interação (comportamento padrão do framework) — como todos os dados estão em memória (nenhuma chamada externa), a reexecução é instantânea.

## Tecnologias utilizadas

**App PWA**
- HTML5 semântico
- CSS: [Tailwind CSS 2.2.19](https://tailwindcss.com/) via CDN (cdnjs) + um pequeno bloco de CSS customizado para os componentes específicos (cards, modal, chips)
- JavaScript (ES6+), sem frameworks e sem build step
- Web App Manifest (`manifest.json`) e Service Worker (`sw.js`) — APIs nativas do navegador, sem biblioteca de PWA

**App Streamlit**
- Python 3.9+
- [Streamlit](https://streamlit.io/) (interface declarativa)
- `base64` e `io` da biblioteca padrão do Python (para decodificar a foto embutida)

**Sem dependências de**: banco de dados, autenticação, APIs externas pagas, frameworks de front-end (React/Vue/etc.), bundlers (Webpack/Vite).

## Principais funcionalidades

- 47 receitas (app PWA) / 35 receitas (app Streamlit) agrupadas por refeição: Café da Manhã, Lanche da Manhã, Almoço, Lanche da Tarde, Jantar e Lanche da Noite.
- Cada receita traz: ingredientes, modo de preparo, rendimento/porção e o benefício nutricional específico para diabetes/hipertensão/colesterol.
- App PWA adicionalmente traz, por receita: tempo de preparo, calorias, carboidrato líquido e sódio estimados, tags de restrição médica e (em algumas) dica de mastigação/digestão.
- Filtro por restrição médica no app PWA (baixo índice glicêmico, baixo sódio, gordura saudável, controle calórico) — lógica "E" (mostra receitas que atendem **todas** as marcadas).
- Filtro por refeição em ambos os apps.
- Calculadora de IMC (app PWA) com classificação por faixa.
- Seção de "trocas inteligentes" de ingredientes (dica do dia rotativa + lista completa).
- Lista de compras da semana, organizada por categoria (hortifrúti, carnes/ovos, mercearia).
- App PWA é instalável na tela de início do celular (ícone próprio, abertura em tela cheia) e funciona offline depois da primeira visita, graças ao Service Worker.

## Regras de negócio

- **Filtro por restrição médica é combinado com "E", não "OU"**: se o usuário marca "Baixo sódio" e "Gordura saudável", só aparecem receitas que têm as duas tags ao mesmo tempo.
- **Classificação de IMC** segue as faixas padrão da OMS (abaixo de 18,5 = abaixo do peso; 18,5–24,9 = adequado; 25–29,9 = sobrepeso; 30–34,9 = obesidade grau I; 35–39,9 = grau II; 40+ = grau III). O app exibe um aviso de que o IMC não substitui avaliação profissional.
- **Valores nutricionais são estimativas aproximadas por porção**, calculadas a partir dos ingredientes descritos — não são valores de laboratório nem substituem rotulagem nutricional oficial. Isso é declarado no rodapé do app.
- **Porções são pensadas para 2 pessoas** (o casal), refletidas no campo "Porção"/"Rendimento" de cada receita.
- **Receitas marcadas como "fim de semana" ou "conforto de domingo"** (ex.: bacalhoada, moqueca, carne de panela) são sugestões para dias com mais tempo de preparo, não uma restrição técnica do app.

## Limitações atuais

- **Dados duplicados entre os dois apps**: as receitas existem em dois formatos (JS e Python) mantidos manualmente. Atualizar uma receita não atualiza a outra automaticamente — é preciso editar os dois arquivos.
- **Nenhuma validação nutricional profissional**: os valores de calorias/carboidrato/sódio foram estimados durante o desenvolvimento, não vieram de uma tabela nutricional certificada (TACO, USDA etc.) nem foram revisados por nutricionista.
- **Dados pessoais reais embutidos no código** (ver [Segurança](#segurança-e-dados-sensíveis) abaixo): nomes, idades, peso e uma foto real do casal. Isso é uma limitação para publicação pública do repositório, não um problema técnico.
- **Dependência de CDN externo**: o Tailwind CSS é carregado de `cdnjs.cloudflare.com`; sem internet na primeira visita, o app PWA carrega sem estilo (o Service Worker só cacheia essa folha de estilos depois da primeira visita bem-sucedida).
- **Sem persistência real de preferências do usuário**: filtros e itens marcados na lista de compras não são salvos entre sessões.
- **Sem testes automatizados**.
- **App Streamlit não é otimizado para celular** (foi por isso que o app PWA foi criado à parte).

## Próximos passos

- Unificar a fonte de dados das receitas (por exemplo, um único arquivo JSON) e gerar as duas interfaces a partir dele, eliminando a duplicação.
- Validar os valores nutricionais com uma tabela oficial (TACO) ou com apoio de um(a) nutricionista.
- Extrair a foto do casal do app Streamlit para um arquivo de imagem separado em vez de base64 embutido no `.py`, facilitando a leitura do código e o histórico do Git.
- Adicionar testes automatizados básicos (ex.: Playwright para o app PWA).
- Persistir preferências do usuário (filtros, itens da lista de compras marcados) em `localStorage`.
- Adicionar uma licença de código aberto ao repositório, se a intenção for compartilhar publicamente.
- Avaliar anonimizar nomes/fotos antes de tornar o repositório público (ver seção de segurança).

## Como executar o projeto

### App PWA (`web-app-pwa/`)

Não precisa de instalação nem de servidor especial para uso local básico:

```bash
cd web-app-pwa
python3 -m http.server 8000
# depois abra http://localhost:8000 no navegador
```

Para instalar no celular como app (ícone na tela de início, uso offline), os arquivos precisam estar hospedados via HTTPS (o Service Worker e o "Adicionar à tela de início" não funcionam plenamente em `file://`). Qualquer hospedagem estática funciona — por exemplo, [Netlify Drop](https://app.netlify.com/drop) (arraste a pasta `web-app-pwa/`) ou GitHub Pages (veja o passo a passo mais abaixo).

### App Streamlit (`streamlit-app/`)

Requer Python 3.9 ou superior.

```bash
cd streamlit-app
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run cardapio_cicinha_gordinho.py
```

O navegador abre automaticamente em `http://localhost:8501`.

## Variáveis de ambiente

**Nenhuma variável de ambiente é necessária para rodar este projeto.** Não há chaves de API, banco de dados, autenticação ou qualquer serviço externo pago envolvido — tudo funciona com dados embutidos no próprio código-fonte. O `.gitignore` já bloqueia arquivos `.env` por padrão, como precaução para o caso de integrações serem adicionadas no futuro.

## Segurança e dados sensíveis

Antes de publicar, foi feita uma varredura por padrões de credenciais (chaves de API, tokens, senhas, segredos) em todos os arquivos do projeto — **nenhuma credencial foi encontrada**. A única URL externa referenciada é a CDN pública do Tailwind CSS, que não expõe nada sensível.

Porém, o projeto contém **dados pessoais reais**, que não são "segredos técnicos" mas merecem atenção antes de tornar o repositório público:

- Nomes reais ("Cicinha" e "Gordinho"), idades e peso do casal, escritos diretamente no texto da interface (`streamlit-app/cardapio_cicinha_gordinho.py` e no cabeçalho do `web-app-pwa/index.html`).
- Uma foto real e identificável do casal, embutida em base64 dentro de `streamlit-app/cardapio_cicinha_gordinho.py` e como arquivo de imagem em `web-app-pwa/casal.jpg`.
- Informações de saúde do casal (diabetes tipo 2, hipertensão, colesterol alto) associadas a esses nomes e a essa foto.

**Recomendação:** confirme com as pessoas retratadas se elas autorizam a publicação pública dessa foto e desses dados de saúde antes de tornar o repositório público no GitHub. Se preferir publicar mesmo assim, considere deixar o repositório **privado**, ou trocar nomes/foto por versões fictícias antes do primeiro commit (isso não foi feito automaticamente para não alterar o código funcional sem sua autorização).

## Estrutura de pastas

```
cardapio-cicinha-gordinho/
├── README.md
├── .gitignore
├── streamlit-app/
│   ├── cardapio_cicinha_gordinho.py
│   └── requirements.txt
├── web-app-pwa/
│   ├── index.html
│   ├── manifest.json
│   ├── sw.js
│   ├── icon-192.png
│   ├── icon-512.png
│   └── casal.jpg
└── archive/
    └── prototipo-html-generico/
        └── cardapio-senior.html
```

## Histórico e arquivo

`archive/prototipo-html-generico/cardapio-senior.html` é o primeiro protótipo feito nesta conversa: um app HTML avulso com 12 receitas genéricas (sem personalização do casal), calculadora de IMC e filtros por restrição médica. Todo esse conteúdo foi posteriormente incorporado ao `web-app-pwa/index.html`, que hoje reúne as 12 receitas genéricas **e** as 35 receitas personalizadas da Cicinha e do Gordinho num único app de 47 receitas. O arquivo antigo foi mantido apenas como registro histórico do desenvolvimento — não é necessário executá-lo nem mantê-lo atualizado.

## Aviso legal

Este projeto tem finalidade educativa e de organização pessoal de cardápio. Os valores nutricionais são estimativas e as informações não substituem orientação de médicos ou nutricionistas.
