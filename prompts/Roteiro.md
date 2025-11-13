faça um texto para ebook, com foco no principio SRP - principio da responsabilidade única. Com exemplos de código, tenha como base o livro Arquitetura Limpa do Uncle Bob 
{REGRAS} 

- CRIE UMA INTRODUÇÃO FALANDO UM POUCO SOBRE O QUE É O SOLID 
- EXPLIQUE SEMPRE DE UMA MANEIRA SIMPLES PARA ATE QUE PESSOAS QUE NÃO SEJAM DA AREA POSSAM ENTENDER. 
- DEIXE O TEXTO ENXUTO 
- SEMPRE UTILIZE CONTEXTO DE CODIGO EM CENARIOS REAIS > SEMPRE DEIXE UM TITULO SUGESTIVO POR TOPICO

{RESULTADO}

Ebook: SRP — O Poder da Responsabilidade Única
1. Introdução — O que é o SOLID e por que ele importa
🧩 As bases do código limpo

Quando falamos de código limpo, é impossível não mencionar os princípios SOLID.
Esses cinco princípios foram popularizados por Robert C. Martin (Uncle Bob) e têm um objetivo simples: ajudar desenvolvedores a criar sistemas fáceis de entender, manter e evoluir.

O SOLID é um acrônimo que representa:

S – Single Responsibility Principle (Princípio da Responsabilidade Única)

O – Open/Closed Principle (Aberto/Fechado)

L – Liskov Substitution Principle (Substituição de Liskov)

I – Interface Segregation Principle (Segregação de Interfaces)

D – Dependency Inversion Principle (Inversão de Dependência)

Neste ebook, vamos focar no primeiro princípio: SRP, o alicerce de todos os outros.

2. O que é o SRP — “Uma classe, um motivo para mudar”
🎯 Foco é o segredo da manutenção

O Princípio da Responsabilidade Única (SRP) diz que uma classe deve ter apenas um motivo para mudar.

Em outras palavras:

“Cada classe deve fazer apenas uma coisa — e fazê-la bem.”

Isso não é apenas sobre dividir código. É sobre organizar responsabilidades.
Quando uma classe faz muitas coisas, ela se torna difícil de testar, difícil de manter e frágil — mudar uma parte pode quebrar outra.

3. Quando uma classe faz demais — Um exemplo comum
⚠️ O perigo do “faz-tudo” no seu código

Imagine que você está criando um sistema simples para gerenciar funcionários:

public class FuncionarioService
{
    public void Cadastrar(Funcionario funcionario)
    {
        // 1. Salva o funcionário no banco
        SalvarNoBanco(funcionario);

        // 2. Envia e-mail de boas-vindas
        EnviarEmailBoasVindas(funcionario);

        // 3. Gera relatório em PDF
        GerarRelatorio(funcionario);
    }

    private void SalvarNoBanco(Funcionario funcionario) { /* ... */ }
    private void EnviarEmailBoasVindas(Funcionario funcionario) { /* ... */ }
    private void GerarRelatorio(Funcionario funcionario) { /* ... */ }
}


Essa classe parece simples, mas tem três responsabilidades:

Persistir dados,

Enviar e-mails,

Gerar relatórios.

Se amanhã o formato do relatório mudar, você vai ter que mexer aqui.
Se o envio de e-mails for alterado, também.
E isso quebra o SRP — essa classe tem vários motivos para mudar.

4. Separando responsabilidades — Aplicando o SRP
🧱 Construindo classes pequenas e coesas

Vamos refatorar o código aplicando o SRP.
Cada classe agora terá uma responsabilidade clara:

public class FuncionarioRepository
{
    public void Salvar(Funcionario funcionario)
    {
        // Lógica de persistência
    }
}

public class EmailService
{
    public void EnviarBoasVindas(Funcionario funcionario)
    {
        // Lógica de envio de e-mail
    }
}

public class RelatorioService
{
    public void Gerar(Funcionario funcionario)
    {
        // Lógica de geração de relatório
    }
}

public class FuncionarioService
{
    private readonly FuncionarioRepository _repo;
    private readonly EmailService _email;
    private readonly RelatorioService _relatorio;

    public FuncionarioService(
        FuncionarioRepository repo,
        EmailService email,
        RelatorioService relatorio)
    {
        _repo = repo;
        _email = email;
        _relatorio = relatorio;
    }

    public void Cadastrar(Funcionario funcionario)
    {
        _repo.Salvar(funcionario);
        _email.EnviarBoasVindas(funcionario);
        _relatorio.Gerar(funcionario);
    }
}


Agora temos cada classe com uma função clara e única.
Se o formato de relatório mudar, você altera apenas o RelatorioService.
Se a lógica de e-mail mudar, só o EmailService é afetado.

O código ficou mais modular, testável e fácil de entender.

5. O SRP na vida real — muito além do código
🏢 Como o princípio se aplica fora da programação

O SRP não é só sobre classes — é sobre organização de responsabilidades em qualquer contexto.

Pense em uma empresa:

O setor financeiro cuida do dinheiro,

O setor de marketing cuida da comunicação,

O RH cuida das pessoas.

Se o financeiro também começasse a fazer marketing, seria confusão na certa.
No código é igual: misturar responsabilidades é abrir espaço para o caos.

6. Conclusão — Menos é mais
💡 Simplicidade é o caminho da clareza

O SRP é o primeiro passo para um código limpo.
Ele ensina que fazer menos, mas com clareza, é melhor do que fazer tudo e perder o controle.

Quando aplicamos o SRP:

O código se torna mais legível,

Mais fácil de testar,

E mais seguro para evoluir.

Lembre-se:

Uma classe, um motivo para mudar.
Esse é o coração do SRP — e o primeiro tijolo da Arquitetura Limpa.