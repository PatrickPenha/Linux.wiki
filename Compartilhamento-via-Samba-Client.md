---
>[!NOTE]
> ***O Samba é um software que tem como principal finalidade o compartilhamento de arquivos de servidores Linux para consumo em computadores Windows. Desta forma, é possível utilizar o Linux como servidor de arquivos, servidor de impressão, entre outros e acessar estas informações através de computadores com Windows.***

---
***Para instalar o Samba Cliente use:***

```bash
yum install samba -y
```

---

***Inicie e Habilite o samba da máquina***

```bash
systemctl start smb #Inicia o serviço
systemctl enable smb #Habilita ele para ser iniciado automaticamente em caso de restart do servidor
```

---

***Pare e Desabilite o firewall da máquina***

```bash
systemctl stop firewalld #Para o serviço
systemctl disable firewalld #Desabilita ele para não iniciado automaticamente em caso de restart do servidor
```

---

***Certifique-se que o estado do SELinux esteja ‘Permissive’ ou ‘Disable’. Acesse [SELinux](https://www.notion.so/SELinux-52dacbceb4b04cc7b77aabaea8cce4d7?pvs=21) caso necessite de alteração.***

```bash
getenforce
```

---

***Crie um repositório/diretório no /mnt da máquina.***

```bash
mkdir -p /mnt/NOME_DO_DIRETÓRIO
```

---

> [!IMPORTANT] 
> <strong><em><u>Um diretório compartilhado via Samba pode ser configurado de duas maneiras: com acesso restrito a um usuário específico ou com acesso livre para qualquer usuário.</u></em></strong>

---

- <strong><em><u>Acesso restrito a um usuário</strong></em></u>
    - ***O dono/grupo do diretório deve ser o usuário em questão.***
    
    ```bash
    chown -R NOME:NOME /mnt/NOME_DO_DIRETÓRIO
    ```
    
    - ***Altere o [global] do arquivo, /etc/samba/smb.conf, pelo seguinte bloco:***
    
    ```bash
    [global]
            workgroup = SAMBA
            security = user
            map to guest = Bad User
            passdb backend = tdbsam
            printing = cups
            printcap name = cups
            load printers = yes
            cups options = raw
    ```
    
    - ***Acrescente no final do arquivo, /etc/samba/smb.conf, o seguinte bloco:***
    
    ```bash
    [NOME_DO_STORAGE]
            comment = COMENTARIO (Opcional)
            path = CAMINHO DO DIRETÓRIO COMPARTILHADO
            browseable = yes
            writable = yes
            valid users = @USUÁRIO DONO DO DIRETÓRIO
    ```
    
    - ***Adicione o usuário ao Samba. Será solicitado uma senha.***
    
    ```bash
    smbpasswd -a USUÁRIO DONO DO DIRETÓRIO
    ```
    
    - ***Salve a mudança no arquivo e reinicie o serviço do Samba Cliente***
    
    ```bash
    systemctl restart smb
    ```
    
    - ***Para realizar teste de acesso ao diretório compartilhado use:***
    
      - **\\\IP_DO_SERVIDOR\NOME_DO_STORAGE**
    
    - ***Ao acessar o storage será solicitado user e pass, deve ser utilizado o usuário dono do diretório e a senha atribuída a ele.***

---

- <strong><em><u>Acesso livre a qualquer usuário</strong></em></u>
    - ***O dono/grupo do diretório deve ser nobody, para livre acesso.***
    
    ```bash
    chown -R nobody:nobody /mnt/NOME_DO_DIRETÓRIO
    ```
    
    - ***Adicionar permissão RWX ao diretório***
    
    ```bash
    chmod -R 777 /mnt/NOME_DO_DIRETÓRIO
    ```
    
    - ***Altere o [global] do arquivo, /etc/samba/smb.conf, pelo seguinte bloco:***
    
    ```bash
    [global]
            workgroup = SAMBA
            security = user
            map to guest = Bad User
            passdb backend = tdbsam
            printing = cups
            printcap name = cups
            load printers = yes
            cups options = raw
    ```
    
    - ***Acrescente no final do arquivo, /etc/samba/smb.conf, o seguinte bloco:***
    
    ```bash
    [NOME_DO_STORAGE]
            path = CAMINHO DO DIRETÓRIO COMPARTILHADO
            public = yes
            browseable = yes
            writable = yes
            guest ok = yes
            create mode = 0777
            directory mode = 0777
    ```
    
    - ***Salve a mudança no arquivo e reinicie o serviço do Samba Cliente***
    
    ```bash
    systemctl restart smb
    ```
    
    - ***Para realizar teste de acesso ao diretório compartilhado use:***
    
      - **\\\IP_DO_SERVIDOR\NOME_DO_STORAGE**
    
    - ***Ao acessar talvez será solicitado user e pass, no entanto basta colocar qualquer coisa para acessar.***

---