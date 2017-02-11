# Template para criar projetos em Django

## Como usar?

1. Crie a pasta do projeto.
2. Crie um virtualenv.
3. Ative o virtualenv.
4. Instale o Django.
5. Crie o projeto.
6. Instale as dependências.
7. Rode o projeto.

```console
mkdir pasta_do_projeto
cd pasta_do_projeto
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install django
django-admin startproject --template https://github.com/sandrofolk/django-project-template/archive/master.zip --extension py,env,md,yml --name Procfile nome_do_projeto .
pip install -r requirements.txt
pip freeze > requirements.txt
pip install -r requirements-dev.txt
python manage.py migrate
python manage.py createsuperuser
```