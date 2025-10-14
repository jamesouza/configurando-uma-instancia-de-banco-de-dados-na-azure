# 🚀 Laboratório DIO: Configurando um Banco de Dados SQL no Microsoft Azure

Este repositório documenta o processo de criação e configuração de uma **Instância Gerenciada de SQL (Azure SQL Managed Instance)** na plataforma Microsoft Azure. O objetivo é servir como um guia prático e material de estudo, aplicando os conceitos aprendidos durante o bootcamp da DIO.

## 🎯 Objetivo do Laboratório

- Criar uma instância de banco de dados SQL totalmente gerenciada na nuvem.
- Configurar a rede necessária (VNet e Sub-rede) para garantir o isolamento e a segurança.
- Conectar à instância a partir de clientes locais em diferentes sistemas operacionais (Windows e Linux).
- Documentar o processo de forma clara e estruturada para futuras consultas.

---

## 📋 Pré-requisitos

- Uma **conta ativa do Microsoft Azure**.
- **Permissões** suficientes para criar recursos, especialmente Redes Virtuais (VNet) e Grupos de Recursos.
- Uma máquina cliente com uma das seguintes ferramentas instaladas:
  - **SQL Server Management Studio (SSMS)** para Windows.
  - **Azure Data Studio** ou **`sqlcmd`** para Windows, Linux ou macOS.

---

## 🔧 Guia Passo a Passo

### Etapa 1: Criação da Instância Gerenciada de SQL

A Instância Gerenciada combina a compatibilidade total com o SQL Server on-premises com os benefícios de um serviço de plataforma (PaaS), como automação de backups, patching e alta disponibilidade.

1.  Acesse o [Portal do Azure](https://portal.azure.com).
2.  Na barra de pesquisa, procure por `Azure SQL Managed Instance` e selecione a opção para criar.
3.  Na aba **Básicos**, preencha os detalhes da instância:

| Campo | Valor Sugerido | Descrição |
| :------------------ | :----------------------------- | :--------------------------------------------------------------- |
| **Assinatura** | *Sua assinatura* | A assinatura onde o recurso será cobrado. |
| **Grupo de Recursos** | `dio-sql-lab-rg` | Um contêiner lógico para agrupar os recursos do laboratório. |
| **Nome da Instância** | `dio-sqlmi-lab` | Nome único para sua instância. |
| **Região** | `Brazil South` | Escolha a região mais próxima para menor latência. |
| **Computação + Armazenamento**| *Padrão (Uso Geral)* | Para laboratórios, a camada de propósito geral é a mais econômica. |
| **Autenticação** | *Autenticação SQL* | Define um login de administrador no nível do servidor. |
| **Logon de admin** | `dioadmin` | Nome do usuário administrador. |
| **Senha** | *Crie uma senha forte* | Anote esta senha, pois será usada para a conexão. |

<br>

#### 🌐 Configuração Crítica de Rede

A Instância Gerenciada **exige** uma **Rede Virtual (VNet)** e uma **sub-rede dedicada**.

4.  Na aba **Rede**, configure da seguinte forma:
    * **Rede Virtual**: Crie uma nova VNet (ex: `dio-sql-vnet`).
    * **Sub-rede**: O portal irá criar automaticamente uma sub-rede. É fundamental que esta sub-rede seja **delegada** ao serviço `Microsoft.Sql/managedInstances`. O portal faz isso por padrão.

> 📸 **Sugestão:** Adicione uma captura de tela aqui mostrando a tela de criação com os campos preenchidos.

5.  Avance para a aba **Revisar + criar** e, após a validação, clique em **Criar**.

---

### Etapa 2: Aguardando o Provisionamento

> ⏳ **Atenção:** A criação de uma Instância Gerenciada de SQL é um processo demorado e pode levar de **30 a 60 minutos** (ou mais, em alguns casos). Este é um bom momento para instalar as ferramentas cliente (SSMS ou Azure Data Studio) se você ainda não as tiver.

---

### Etapa 3: Conectando-se à Instância

Após a conclusão do provisionamento, precisamos obter o endpoint de conexão e configurar o acesso.

1.  Navegue até o recurso da Instância Gerenciada recém-criada.
2.  No menu lateral, vá para **Visão Geral**.
3.  Localize e copie o nome do **Host**. Ele será parecido com: `dio-sqlmi-lab.xxxxxxxx.database.windows.net`.

> 📸 **Sugestão:** Adicione uma captura de tela da tela de Visão Geral, destacando o nome do Host.

#### 🪟 Conexão via Windows (SQL Server Management Studio - SSMS)

1.  Abra o SSMS.
2.  Na janela de conexão, preencha:
    * **Server name**: Cole o nome do **Host** copiado do portal.
    * **Authentication**: `SQL Server Authentication`.
    * **Login**: `dioadmin` (ou o usuário que você definiu).
    * **Password**: A senha que você criou.
3.  Clique em **Connect**.

#### 🐧 Conexão via Linux/macOS (Azure Data Studio)

1.  Abra o Azure Data Studio.
2.  Crie uma nova conexão e preencha os detalhes:
    * **Server**: Cole o nome do **Host**.
    * **Authentication type**: `SQL Login`.
    * **User name**: `dioadmin`.
    * **Password**: A senha que você criou.
3.  Clique em **Connect**.

---

### Etapa 4: Verificando a Conexão ✅

Uma vez conectado, execute uma query simples para confirmar que tudo está funcionando corretamente.

```sql
SELECT @@SERVERNAME AS ServerName, DB_NAME() AS DatabaseName;
SELECT name, create_date FROM sys.databases;
