# LH Pet — Aplicação Web MVC

Atividade de Codificação Back-End do SENAI: aplicação ASP.NET Core MVC para exibir listas de clientes e fornecedores de uma clínica veterinária.

## Estrutura MVC

- **Models:** `Cliente` e `Fornecedor`.
- **Controller:** `HomeController`, responsável por criar os objetos, preencher as listas e enviá-las à View.
- **View:** `Views/Home/Index.cshtml`, responsável por exibir os registros em tabelas.

## Como executar

É necessário ter o SDK do .NET instalado.

```powershell
dotnet restore
dotnet build
dotnet run
```

Depois, abra no navegador o endereço HTTPS ou HTTP informado no terminal.

## Publicação no GitHub

Dentro da pasta do projeto:

```powershell
git init
git add .
git commit -m "Atividade MVC LH Pet"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/LHPet-MVC.git
git push -u origin main
```

Caso o repositório já possua um `origin`, use:

```powershell
git remote set-url origin https://github.com/SEU-USUARIO/LHPet-MVC.git
```
