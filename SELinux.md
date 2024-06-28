---

> [!NOTE]
>***Security-Enhanced Linux (SELinux) é uma arquitetura de segurança para sistemas Linux que permite que administradores tenham mais controle sobre quem pode acessar o sistema. Mais em [redhat.com](https://www.redhat.com/pt-br/topics/linux/what-is-selinux).***

---

***Para verificar o estado do SELinux do servidor use:***

```bash
getenforce
```

---

***Existem três possíveis estados para o SELinux:***

- <u>***Enforcing***</u>: Neste estado, as políticas de segurança do SELinux são aplicadas e qualquer ação que viole essas políticas será bloqueada.
- <u>***Permissive***</u>: Neste estado, as políticas de segurança são carregadas e violadas, mas as ações que violam as políticas não são bloqueadas. Em vez disso, as violações são apenas registradas no log. Este modo é útil para depuração e desenvolvimento de políticas, pois permite ver o que seria bloqueado sem realmente impedir a execução das ações.
- <u>***Disabled***</u>: Neste estado, o SELinux está desativado e nenhuma política de segurança é aplicada.

---

***Em caso de necessidade de alteração do estado SELinux há o comando setenforce.***

```bash
setenforce 0  # Muda para Permissive
setenforce 1  # Muda para Enforcing
```

---

***No entanto, caso o servidor seja reiniciado, esta alteração volta para a padrão ‘Enforcing’.***

***Para tornar esta alteração permanente, acesse o diretório <u>/etc/selinux/config</u> e altere o <u>SELINUX=enforcing</u> para <u>SELINUX=disable</u>. Quando reiniciado o servidor o SELinux terá o estado Disable.***

---