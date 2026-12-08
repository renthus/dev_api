# Dev API — Flask & Flask-RESTful

<p>
   <img src="http://img.shields.io/static/v1?label=STATUS&message=CONCLU%C3%8DDO&color=GREEN&style=for-the-badge"/>
</p>

### Tópicos

- [Descrição do projeto](#descrição-do-projeto)

- [Funcionalidades](#funcionalidades)

- [Tecnologias utilizadas](#tecnologias-utilizadas)

- [Acesso ao projeto](#acesso-ao-projeto)

- [Abrir e executar o projeto](#abrir-e-executar-o-projeto)

- [Desenvolvedores](#desenvolvedores)

## Descrição do projeto

<p align="justify">
API REST desenvolvida em Python com Flask e Flask-RESTful para gerenciamento de desenvolvedores e suas habilidades técnicas via requisições HTTP (GET, POST, PUT e DELETE). O projeto apresenta duas implementações comparativas — uma com rotas puras do Flask (<code>app.py</code>) e outra orientada a recursos com Flask-RESTful (<code>app_restful.py</code> e <code>habilidades.py</code>) — demonstrando boas práticas de criação e consumo de APIs JSON.
</p>

## Funcionalidades

:heavy_check_mark: `CRUD completo de desenvolvedores:` listagem, consulta por ID, criação, atualização e remoção via JSON.

:heavy_check_mark: `Endpoint de habilidades:` rota dedicada (`habilidades.py`) para exposição das competências técnicas.

:heavy_check_mark: `Duas abordagens REST:` implementação com Flask tradicional (`app.py`) e arquitetura orientada a recursos com Flask-RESTful (`app_restful.py`).

:heavy_check_mark: `Respostas estruturadas em JSON:` tratamento de erros para registros inexistentes e retorno padronizado.

## Tecnologias utilizadas
<p>
<img align="center" alt="Renato-Python" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg">
<img align="center" alt="Renato-Flask" height="30" width="40" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/flask/flask-original.svg">
<img align="center" alt="Renato-VSCode" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vscode/vscode-original.svg">
</p>

## Acesso ao projeto

Você pode [acessar o código fonte do projeto](https://github.com/renthus/dev_api).

## Abrir e executar o projeto

```bash
git clone https://github.com/renthus/dev_api.git
cd dev_api
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app_restful.py
```

## Desenvolvedores
| [<img src="https://avatars.githubusercontent.com/u/49447595?v=4" width=115><br><sub>Renato Maldonado</sub>](https://github.com/renthus)
| :---: |
