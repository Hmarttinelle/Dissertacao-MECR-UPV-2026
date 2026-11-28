# Análise e dimensionamento de secções em betão armado

![Build Status](https://img.shields.io/badge/build-passing-brightgreen) <!-- placeholder badge -->

Este repositório contém o documento da dissertação associado ao desenvolvimento de uma aplicação M.J. Structural Tools.

## Sumário
- [Resumo](#resumo)
- [Palavras‑chave](#palavras‑chave)
- [Aplicação Web e Código Fonte](#aplicação-web-e-código-fonte)
- [Requisitos](#requisitos)
- [Como Correr a Aplicação Localmente](#como-correr-a-aplicação-localmente)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Testes](#testes)
- [Licença](#licença)
- [Contribuindo](#contribuindo)

## Resumo

O dimensionamento de secções de betão armado exige a aplicação de modelos resistentes e a verificação das condições de equilíbrio, tendo em conta o comportamento dos materiais. A transposição destes procedimentos para uma ferramenta informática facilita a repetição dos cálculos, mas requer que as hipóteses utilizadas e os resultados intermédios permaneçam acessíveis ao utilizador. Este trabalho descreve o desenvolvimento e a verificação da \\textit{M.J. Structural Tools v1.2}, uma aplicação web de caráter académico destinada ao estudo de secções retangulares de vigas e pilares, com base nos modelos considerados na NP EN 1992-1-1:2010.

## Palavras‑chave
Betão armado; Eurocódigo 2; Flexão simples; Flexão composta; Dimensionamento de secções; Python; Django.

## Aplicação Web e Código Fonte

* **Código Fonte da Aplicação:** https://github.com/Hmarttinelle/M.J_Structural_Tools.git
* **Aplicação Online (Live Demo):** https://pv27108.pythonanywhere.com/

## Requisitos
- Python >= 3.9
- Django >= 4.0
- Sistema operacional: Windows 10/11 ou Linux/macOS
- Git (para clonar o repositório)

## Como Correr a Aplicação Localmente

1. **Clonar o repositório da aplicação:**
   ```bash
   git clone https://github.com/Hmarttinelle/M.J_Structural_Tools.git
   cd M.J_Structural_Tools
   ```
2. **Criar e ativar o ambiente virtual (Recomendado):**
   ```bash
   python -m venv venv
   # No Windows:
   venv\\Scripts\\activate
   # No Linux/Mac:
   source venv/bin/activate
   ```
3. **Instalar as dependências (Requirements):**
   ```bash
   pip install -r requirements.txt
   ```
4. **Aplicar as migrações à base de dados:**
   ```bash
   python manage.py migrate
   ```
5. **Iniciar o servidor de desenvolvimento:**
   ```bash
   python manage.py runserver
   ```
Após estes passos, a aplicação estará disponível e a correr no seu browser em `http://127.0.0.1:8000/`.

## Estrutura do Projeto
```
README.md
requirements.txt
manage.py
/dissertação_hilder_silva/   # Código da dissertação
/MJ_Structural_Tools/          # Código da aplicação Django
    ├─ mjstructural/          # App principal
    ├─ static/                # Arquivos estáticos
    ├─ templates/             # Templates HTML
    └─ ...
``` 

## Testes
Para executar os testes unitários da aplicação:
```bash
python -m unittest discover tests
```

## Licença
Este projeto está licenciado sob a MIT License – veja o arquivo [LICENSE](LICENSE) para detalhes.

## Contribuindo
1. Fork o repositório
2. Crie uma branch `feature/nome-da-funcionalidade`
3. Submeta um Pull Request
