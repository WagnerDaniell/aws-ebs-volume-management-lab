# 🗄️ Lab AWS EBS: Criando, Montando e Gerenciando Volumes de Armazenamento EC2

![AWS EBS](https://img.shields.io/badge/AWS-EBS-orange?logo=amazonaws) ![EC2](https://img.shields.io/badge/Compute-EC2-blue) ![Storage](https://img.shields.io/badge/Storage-Block-green) ![Linux](https://img.shields.io/badge/OS-Linux-yellow)

## 📋 Objetivos do Laboratório

Após concluir este laboratório, você será capaz de:
- 🏗️ Criar e configurar volumes EBS (Amazon Elastic Block Store)
- ⚡ Anexar e montar volumes em instâncias EC2
- 📸 Criar snapshots de backup de volumes EBS
- 🔄 Restaurar volumes a partir de snapshots
- 💾 Gerenciar sistemas de arquivos Linux com EBS

## 🏗️ Cenário da Arquitetura

| Componente | Serviço AWS | Função | Configuração |
|------------|-------------|--------|--------------|
| **Instância** | Amazon EC2 | Host principal de computação | Nome: `Lab`, t2.micro |
| **Volume Raiz** | Amazon EBS | Volume do sistema operacional | 8 GiB gp2, `/dev/nvme0n1p1` |
| **Volume de Dados** | Amazon EBS | Armazenamento adicional | 1 GiB gp2, `/dev/sdb` |
| **Volume Restaurado** | Amazon EBS | Backup recuperado | 20 GiB gp3, `/dev/sdc` |
| **Snapshot** | Amazon EBS | Ponto de recuperação | Backup do volume de dados |

## 🚀 Execução Passo a Passo

### 1. **Criação do Volume EBS**
![Diagrama EBS](images/foto1.jpeg)

**Configurações do Volume:**
```yaml
Tipo: General Purpose SSD (gp2)
Tamanho: 1 GiB
Zona de Disponibilidade: us-west-2a
Tags: Name=My Volume
```
![Criação do Volume](images/foto2.jpeg)

### 2. **Anexação do Volume à Instância EC2**
```bash
# Volume criado com sucesso
Volume ID: vol-08deb92a9cc2009b7
Status: Available → In-use
Dispositivo: /dev/sdb
```
![Detalhes do Volume](images/foto3.jpeg)

### 3. **Preparação do Sistema de Arquivos**
```bash
# Verificar armazenamento disponível
[ec2-user@ip-10-1-11-233 ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  1.7G  6.4G  22% /

# Criar sistema de arquivos ext3
[ec2-user@ip-10-1-11-233 ~]$ sudo mkfs -t ext3 /dev/sdb
mke2fs 1.42.9 (28-Dec-2013)
Filesystem label=
OS type: Linux
Block size=4096 (log=2)
Fragment size=4096 (log=2)
...
Writing superblocks and filesystem accounting information: done
```
![Criação do Filesystem](images/foto4.jpeg)

### 4. **Montagem e Configuração do Volume**
```bash
# Criar diretório de montagem
[ec2-user@ip-10-1-11-233 ~]$ sudo mkdir /mnt/data-store

# Montar volume
[ec2-user@ip-10-1-11-233 ~]$ sudo mount /dev/sdb /mnt/data-store

# Configurar montagem automática no boot
[ec2-user@ip-10-1-11-233 ~]$ echo "/dev/sdb /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab

# Verificar configuração
[ec2-user@ip-10-1-11-233 ~]$ cat /etc/fstab
UUID=15b6c05d-6bef-4b6e-9b7f-d75bdc555c90 / xfs defaults,noatime 1 1
/dev/sdb /mnt/data-store ext3 defaults,noatime 1 2
```
![Configuração fstab](images/foto5.jpeg)

### 5. **Teste de Escrita e Leitura**
```bash
# Verificar montagem
[ec2-user@ip-10-1-11-233 ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  1.7G  6.4G  22% /
/dev/nvme1n1    20G   156K  19G   1% /mnt/data-store

# Criar arquivo de teste
[ec2-user@ip-10-1-11-233 ~]$ sudo sh -c "echo some text has been written > /mnt/data-store/file.txt"

# Ler conteúdo
[ec2-user@ip-10-1-11-233 ~]$ cat /mnt/data-store/file.txt
some text has been written
```
![Montagem e Teste](images/foto6.jpeg)
![Escrita e Leitura](images/foto7.jpeg)

### 6. **Criação de Snapshot de Backup**
```yaml
Snapshot Configuration:
Volume Fonte: vol-08deb92a9cc2009b7 (My Volume)
Descrição: Snapshot do meu EBS Volume
Tags: Name=My Snapshot
```
![Criação de Snapshot](images/foto8.jpeg)

### 7. **Simulação de Perda de Dados**
```bash
# Excluir arquivo de teste
[ec2-user@ip-10-1-11-233 ~]$ sudo rm /mnt/data-store/file.txt

# Verificar exclusão
[ec2-user@ip-10-1-11-233 ~]$ ls /mnt/data-store/file.txt
ls: cannot access /mnt/data-store/file.txt: No such file or directory
```
![Exclusão de Arquivo](images/foto9.jpeg)

### 8. **Restauração a partir do Snapshot**
```yaml
# Novo volume do snapshot
Tipo: General Purpose SSD (gp3)
Tamanho: 20 GiB
IOPS: 3000
Throughput: 125 MB/s
Zona: us-west-2a
Tags: Name=Restored Volume
```
![Volume do Snapshot](images/foto10.jpeg)

### 9. **Lista de Volumes Disponíveis**
![Lista de Volumes](images/foto11.jpeg)

### 10. **Montagem do Volume Restaurado**
```bash
# Criar novo diretório de montagem
[ec2-user@ip-10-1-11-233 ~]$ sudo mkdir /mnt/data-store2

# Montar volume restaurado
[ec2-user@ip-10-1-11-233 ~]$ sudo mount /dev/sdc /mnt/data-store2

# Verificar montagem
[ec2-user@ip-10-1-11-233 ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  1.7G  6.4G  22% /
/dev/nvme1n1    20G   156K  19G   1% /mnt/data-store
/dev/nvme2n1    20G   160K  19G   1% /mnt/data-store2

# Verificar arquivo restaurado
[ec2-user@ip-10-1-11-233 ~]$ ls /mnt/data-store2/file.txt
/mnt/data-store2/file.txt
```
![Restauração Completa](images/foto13.jpeg)

## 🏗️ Arquitetura Técnica Detalhada

### **Hierarquia de Armazenamento EBS**
```
Região AWS (us-west-2)
    ↓
Zona de Disponibilidade (us-west-2a)
    ↓
Volume EBS (gp2/gp3) → Anexado → Instância EC2
    ↓
Snapshot EBS → Armazenado → Amazon S3
```

### **Tipos de Volume Utilizados**
1. **gp2 (General Purpose SSD)**
   - Performance baseline: 3 IOPS/GB
   - Burst até 3.000 IOPS
   - Ideal para workloads variáveis

2. **gp3 (General Purpose SSD)**
   - Performance separada do tamanho
   - 3.000 IOPS base + 125 MB/s throughput
   - Mais econômico para volumes grandes

### **Comandos Linux Essenciais**
```bash
# Gerenciamento de Filesystem
sudo mkfs -t ext3 /dev/sdb          # Criar filesystem
sudo mount /dev/sdb /mnt/data-store # Montar volume
sudo umount /mnt/data-store         # Desmontar volume

# Verificação
df -h                               # Espaço em disco
lsblk                               # Listar dispositivos de bloco
blkid                               # Identificar filesystems

# Configuração Persistente
/etc/fstab                          # Tabela de filesystems
```

### **Fluxo de Backup e Restore**
```
[Volume Ativo] --snapshot--> [Snapshot EBS]
       ↑                            ↓
[Perda de Dados]           [Volume Restaurado]
       ↑                            ↓
[Restauração] <----------- [Montagem e Acesso]
```

## 📊 Conclusões e Aprendizados

### ✅ **Competências Desenvolvidas**
- **Provisionamento EBS**: Criação e configuração de volumes de armazenamento
- **Integração EC2**: Anexação e montagem em instâncias Linux
- **Gestão de Filesystem**: Configuração de sistemas de arquivos ext3
- **Backup Estratégico**: Criação e gerenciamento de snapshots
- **Recuperação de Desastres**: Restauração completa de volumes

### 🎯 **Lições Aprendidas**
1. **Zonas de Disponibilidade**: Volumes devem estar na mesma AZ da instância
2. **Persistência de Montagem**: `/etc/fstab` garante montagem automática no boot
3. **Eficiência de Snapshots**: Apenas blocos usados são copiados
4. **Flexibilidade de Restauração**: Novos volumes podem ter configurações diferentes
5. **Separação Dados/OS**: Melhor prática para facilitar backups

### 💡 **Casos de Uso Reais**
- **Aplicações de Banco de Dados**: MySQL, PostgreSQL em volumes dedicados
- **Armazenamento de Logs**: Dados de aplicação separados do sistema
- **Ambientes de Desenvolvimento**: Snapshots para rollback seguro
- **Disaster Recovery**: Backup cross-AZ/cross-region
- **Expansão de Armazenamento**: Aumentar capacidade sem downtime

## ⚠️ Boas Práticas Identificadas

### **Segurança**
```bash
# 1. Criptografia EBS (não utilizado neste lab, mas recomendado)
# 2. Controle de acesso via IAM policies
# 3. Snapshots regulares para backup
```

### **Performance**
```bash
# 1. Escolher tipo correto (gp2 para geral, io1 para alta performance)
# 2. Monitorar métricas no CloudWatch
# 3. Considerar EBS-optimized instances
```

### **Custos**
```bash
# 1. Snapshots são cobrados por espaço utilizado
# 2. Volumes ociosos ainda geram custos
# 3. gp3 geralmente mais econômico que gp2 para volumes > 100GB
```

## 📚 Recursos Adicionais

### **Documentação Oficial AWS**
- [📘 Amazon EBS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html)
- [📗 EC2 Instance Store vs EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)
- [📙 EBS Snapshots Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)

### **Comandos Úteis para Expansão**
```bash
# Expandir volume sem perda de dados
sudo growpart /dev/nvme1n1 1
sudo resize2fs /dev/nvme1n1p1

# Migrar volume entre instâncias
# 1. Desanexar volume
# 2. Anexar a nova instância
# 3. Montar filesystem
```

### **Próximos Passos Recomendados**
1. **EBS Encryption**: Habilitar criptografia para volumes sensíveis
2. **Multi-Attach**: Configurar volumes para múltiplas instâncias (io2)
3. **Lifecycle Manager**: Automatizar snapshots
4. **Cross-Region Copy**: Replicar snapshots para outras regiões
5. **Performance Monitoring**: Configurar alarmes no CloudWatch

---

**Laboratório Concluído com Sucesso!** ✅  
*Domínio de provisionamento, montagem e backup de volumes EBS em instâncias EC2 Linux*