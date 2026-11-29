
# Sistema Acadêmico — Cadastro de Alunos e Cursos

Este projeto consiste em uma aplicação web desenvolvida com Python e Django, com o objetivo de facilitar o gerenciamento de alunos e cursos de uma instituição de ensino.

O sistema permite cadastrar alunos, registrar cursos e estabelecer vínculos entre eles, possibilitando identificar quais cursos cada aluno está frequentando. Também conta com o Django Admin, que oferece uma área administrativa para organizar e gerenciar os registros.

## Funcionalidades

- **Cadastro de alunos:** permite registrar informações como nome, e-mail e data de nascimento.
- **Cadastro de cursos:** possibilita adicionar cursos com nome, descrição e carga horária.
- **Vínculo entre alunos e cursos:** um aluno pode estar matriculado em vários cursos, assim como um curso pode possuir vários alunos.
- **Painel administrativo:** permite cadastrar, consultar, editar e excluir alunos e cursos por meio do Django Admin.
- **Listagem de alunos:** apresenta os alunos cadastrados e os respectivos cursos em que estão matriculados.
- **Listagem de cursos:** exibe os cursos disponíveis, suas descrições e cargas horárias.

## Tecnologias utilizadas

- Python
- Django
- HTML
- SQLite

## Estrutura do projeto

```text
back-end1/
│
├── alunos/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── sistema_academico/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── templates/
│   ├── alunos.html
│   └── cursos.html
│
├── .gitignore
├── manage.py
├── README.md
└── requirements.txt
```

### Organização dos arquivos

- **alunos/models.py:** define os modelos Aluno e Curso e o relacionamento entre eles.
- **alunos/admin.py:** registra os modelos para que possam ser gerenciados pelo painel administrativo.
- **alunos/views.py:** contém as funções responsáveis por buscar os dados no banco e encaminhá-los para as páginas HTML.
- **alunos/urls.py:** define os endereços utilizados para acessar as páginas de alunos e cursos.
- **sistema_academico/settings.py:** reúne as configurações principais do projeto Django.
- **sistema_academico/urls.py:** organiza as rotas principais da aplicação.
- **templates/:** contém os arquivos HTML utilizados para apresentar as informações no navegador.
- **manage.py:** permite executar comandos administrativos do Django.

## Páginas e rotas disponíveis

| Endereço | Descrição |
|---|---|
| `/alunos/` | Exibe a relação de alunos cadastrados, seus dados e os cursos em que estão matriculados. |
| `/cursos/` | Apresenta os cursos cadastrados, suas descrições e cargas horárias. |
| `/admin/` | Acessa o painel administrativo do Django para gerenciar alunos e cursos. |

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/sistema-academico.git
cd sistema-academico
```

### 2. Criar um ambiente virtual

```bash
python -m venv venv
```

### 3. Ativar o ambiente virtual

No Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Instalar as dependências

```bash
python -m pip install -r requirements.txt
```

### 5. Aplicar as migrações do banco de dados

```bash
python manage.py migrate
```

### 6. Criar um usuário administrador

```bash
python manage.py createsuperuser
```

### 7. Iniciar o servidor

```bash
python manage.py runserver
```

Depois de iniciar o servidor, acesse:

- Página de alunos: http://127.0.0.1:8000/alunos/
- Página de cursos: http://127.0.0.1:8000/cursos/
- Painel administrativo: http://127.0.0.1:8000/admin/

## Consideração final

O desenvolvimento deste projeto me deu a oportunidade de trabalhar com conceitos fundamentais de Django, o projeto me ajudou a compreender melhor como diferentes partes de uma aplicação web se conectam para apresentar e gerenciar informações.
