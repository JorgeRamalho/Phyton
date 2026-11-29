# PhytonFree

Portal de estudos em Python para quem começa do primeiro `print` e segue a trilha até o projeto final.

🌐 **Site:** [https://phyton-ten.vercel.app/](https://phyton-ten.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Phyton](https://github.com/JorgeRamalho/Phyton)

## Sobre

O PhytonFree é uma escola de programação no navegador: cadastro do aluno, sala de aula em vídeo, exercícios com pontuação e um mapa da linguagem. O progresso fica gravado no navegador. Com o motor Python ligado, a execução usa o interpretador da máquina, a matrícula fica no servidor e o progresso sincroniza.

## Funcionalidades

- Cadastro e área do aluno, com nível, XP, meta de estudo e próximo passo da trilha
- Sala de aula com doze aulas em vídeo, notas e marcação de conclusão
- Exercícios por módulo, do primeiro `print` ao projeto final, com correção e pontuação
- Editor na página de exercícios para escrever e executar código Python
- Curva de evolução com gráfico e progresso por módulo
- Documentação da linguagem, com exemplos e links para a referência oficial
- Motor local em FastAPI: executa Python, autentica a matrícula, grava o progresso em SQLite e emite JWT
- Execução no navegador com Skulpt quando a API está desligada
- Painel local de matrículas e progresso, em `pages/admin.html`

## Tecnologias

- HTML, CSS e JavaScript
- Python com FastAPI, Uvicorn e Pydantic
- SQLite e JWT (PyJWT)
- Skulpt, para executar Python no navegador
- pytest, nos testes da API

## Como executar

O front-end é um site estático. O script `start` sobe um servidor local na porta `4173`:

```bash
git clone https://github.com/JorgeRamalho/Phyton.git
cd Phyton
npm start
```

O site abre em `http://localhost:4173`. A entrada é o arquivo `index.html`, que também pode ser aberto direto no navegador. A API aceita ainda a origem do Live Server na porta `5501`.

Para execução real, matrícula no servidor e sincronização de progresso, instale as dependências do motor e use o script `api` (porta `8765`):

```bash
cd backend
pip install -r requirements.txt
cd ..
npm run api
```

A API sobe em `http://127.0.0.1:8765`. Com ela ligada, o laço da página inicial usa o Python da máquina, os exercícios podem ser corrigidos no servidor e o login grava a matrícula em `backend/data/`. A variável opcional `PHYTONFREE_JWT_SECRET` define o segredo do token.

Os testes da API usam o script `test:api`:

```bash
npm run test:api
```

Sem a API, o portal continua com Skulpt no navegador e correção local.

## Estrutura do projeto

O mapa completo das pastas está em [docs/04-estrutura.md](docs/04-estrutura.md). O índice da documentação de produto e engenharia fica em [docs/README.md](docs/README.md). A documentação da linguagem para o aluno é outra página: `pages/docs.html`.

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página inicial |
| `pages/` | Telas do portal (aluno, cadastro, sala, exercícios, evolução, docs e painel) |
| `css/` | Estilos por camada |
| `js/` | Scripts do portal, da trilha e do cliente da API |
| `backend/` | API FastAPI, SQLite e testes |
| `assets/` | Marca e ícones |
| `docs/` | Documentação extra do repositório |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
