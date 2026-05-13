# Swap

## 1. Verificar o Swap atual

Antes de começar, verifique se o sistema já possui algum Swap ativo:

Bash

```
sudo swapon --show
```

Se o comando não retornar nada, você não tem Swap configurado.

------

## 2. Criar o arquivo de Swap

Vamos criar um arquivo chamado `swapfile` na raiz do sistema. Usaremos o comando `fallocate`, que é mais rápido que o tradicional `dd`.

Bash

```
# Cria um arquivo de 4 Gigabytes
sudo fallocate -l 4G /swapfile
```

*Nota: Se o `fallocate` não estiver disponível ou der erro, use:* `sudo dd if=/dev/zero of=/swapfile bs=1M count=4096`

------

## 3. Ajustar as permissões

Por segurança, apenas o usuário **root** deve ter permissão para ler ou escrever no arquivo de Swap.

Bash

```
sudo chmod 600 /swapfile
```

------

## 4. Ativar o arquivo como Swap

Agora, precisamos formatar o arquivo para que o Linux o reconheça como área de troca e, em seguida, ativá-lo.

Bash

```
# Formata o arquivo
sudo mkswap /swapfile

# Ativa o arquivo no sistema
sudo swapon /swapfile
```

------

## 5. Tornar a alteração permanente

Se você reiniciar o servidor agora, o Swap desaparecerá. Para torná-lo permanente, precisamos adicioná-lo ao arquivo `/etc/fstab`.

1. Faça um backup do arquivo original:

   Bash

   ```
   sudo cp /etc/fstab /etc/fstab.bak
   ```

2. Adicione a linha de configuração:

Bash

```
   echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

------

## 6. Ajustes de Performance (Opcional, mas recomendado)

Existem dois parâmetros que ditam como o Ubuntu usa o Swap:

### Swappiness

Define a frequência com que o sistema usa o Swap. O valor vai de 0 a 100. Em servidores, um valor baixo (como **10**) é ideal para priorizar a RAM física.

- **Verificar atual:** `cat /proc/sys/vm/swappiness`
- **Mudar para 10:** `sudo sysctl vm.swappiness=10`

### Cache Pressure

Define como o sistema remove dados de cache do sistema de arquivos. Um valor de **50** costuma ser mais equilibrado.

- **Mudar para 50:** `sudo sysctl vm.vfs_cache_pressure=50`

> **Dica:** Para manter esses valores após o reboot, adicione-os ao final do arquivo `/etc/sysctl.conf`.