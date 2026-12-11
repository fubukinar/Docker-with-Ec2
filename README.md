# Docker no Amazon EC2

Script de inicialização (**user data**) para preparar uma instância **Amazon Linux no EC2** com Git e Docker instalados e o serviço ativo na subida da máquina.

## O que o script faz

Arquivo: `userdata_amazonlinux2025`

1. Atualiza os pacotes do sistema (`yum update`)
2. Instala o **Git**
3. Instala o **Docker**
4. Adiciona o usuário `ssm-user` ao grupo `docker`, para usar Docker sem `sudo`
5. Habilita e inicia o serviço do Docker com `systemctl`

## Como usar

1. Crie uma instância EC2 com Amazon Linux
2. Em **Advanced details > User data**, cole o conteúdo de `userdata_amazonlinux2025`
3. Inicie a instância e aguarde a inicialização
4. Conecte via SSM ou SSH e confira com:

```bash
docker --version
git --version
systemctl status docker
```

## Tecnologias

![AWS](https://img.shields.io/badge/AWS_EC2-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Shell](https://img.shields.io/badge/Shell_Script-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

## Autor

**Alexsander Rodrigues** — [github.com/fubukinar](https://github.com/fubukinar)
