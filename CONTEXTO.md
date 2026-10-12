# CONTEXTO DA SESSÃO

- **Última atualização:** 2026-10-12 14:33
- **Sessão nº:** 1
- **Status geral:** bloqueado (aguardando decisão de idioma e renomeação do repositório)

## 1. Objetivo da tarefa
Construir um portfólio pessoal hospedado no GitHub Pages do perfil `marcospontoexe`, para apoiar a mudança de carreira de desenvolvedor de robótica para machine learning.

## 2. Já feito ✅
- Análise dos repositórios locais, do perfil do LinkedIn ([perfil.pdf](../perfil.pdf)) e das publicações ([publicações.pdf](../publicações.pdf)).
- Definidos posicionamento, projetos em destaque e o que fica de fora: ver [DOCS/selecao-projetos.md](DOCS/selecao-projetos.md).
- Regra de handoff copiada para [CLAUDE.md](CLAUDE.md).

## 3. Em andamento 🔧
- Nenhum código do site foi escrito ainda. O repositório só tem [README.md](README.md) (vazio), [LICENSE](LICENSE), [CLAUDE.md](CLAUDE.md) e este arquivo.

## 4. Próximos passos (planejado) 📋
1. Usuário renomeia o repositório no GitHub para `marcospontoexe.github.io` (Settings → Repository name).
2. Usuário decide o idioma do site (recomendação: português agora, inglês depois).
3. Criar `index.html` + `style.css` (página única, HTML/CSS puro, sem build) com seções: Sobre → Projetos de ML → Robótica e embarcados → Experiência → Formação → Contato. Conteúdo conforme [DOCS/selecao-projetos.md](DOCS/selecao-projetos.md).
4. Deixar espaço reservado para o futuro projeto de ML + robótica (percepção).
5. Ativar o Pages (branch `main`, raiz) e testar.

## 5. Decisões e raciocínio 🧠
- Um único portfólio focado em ML; robótica como prova de rigor, não como identidade principal. Evitar quatro áreas com o mesmo peso (sinaliza generalista).
- Apenas 4 projetos de ML em destaque + seção compacta de robótica. Projetos de curso e linguagens genéricas ficam fora.
- Fio condutor: rigor na avaliação de modelos (tirado das publicações do LinkedIn).
- HTML/CSS puro escolhido por publicar direto no Pages sem etapa de build.
- Correção registrada: o projeto do mini-índice NÃO tem README vazio — o conteúdo está em `IA/predição do mini índice/classificação/README.md` — e já usa deep learning (CNN 1D, LSTM, TCN).

## 6. Estado do projeto / ambiente
- Repositório: [marcospontoexe.github.com](.) → remoto `https://github.com/marcospontoexe/marcospontoexe.github.com.git`, branch `main`.
- Alterações não commitadas: [CLAUDE.md](CLAUDE.md), [CONTEXTO.md](CONTEXTO.md), [DOCS/selecao-projetos.md](DOCS/selecao-projetos.md).
- `git` não está no PATH do PowerShell nesta máquina (provável uso do GitHub Desktop).

## 7. Bloqueios e pendências ⚠️
- Nome do repositório: o Pages de perfil exige `marcospontoexe.github.io`.
- Decisão de idioma do site (português, inglês ou ambos).

## 8. Comandos úteis
- Visualizar localmente: abrir `index.html` no navegador, ou `python -m http.server 8000` na raiz do repositório e acessar `http://localhost:8000`.

## 9. Como retomar
Leia este arquivo e [DOCS/selecao-projetos.md](DOCS/selecao-projetos.md). Confirme com o usuário se o repositório já foi renomeado e qual idioma foi escolhido; depois execute a seção 4 a partir do passo 3.
