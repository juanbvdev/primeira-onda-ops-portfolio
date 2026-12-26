# Primeira Onda OPS

[English](README.md) · **Português** · **Em produção · v1.0.0 · 26 de dezembro de 2026**

Desenvolvi o OPS para uma escola de surf no litoral gaúcho. Pelo celular, as famílias solicitam aulas, os instrutores consultam a escala e a gestão acompanha a agenda, os créditos e o financeiro.

![A aula das 08h30 na visão do instrutor, da gestão e da família](assets/cover.png)

*Capturas da interface 1.0 em ambiente local, com pessoas, horários e valores fictícios. O código-fonte e os ambientes operacionais são privados.*

## Uma aula, três perspectivas

Uma família pode reservar duas vagas com o mesmo pacote. O instrutor precisa saber quantos alunos vão entrar no mar. A família quer conferir os créditos reservados. A escola precisa calcular a remuneração de quem deu a aula. Quando essas informações ficam espalhadas entre mensagens e registros separados, uma mudança de plano pode passar despercebida.

Organizei o OPS em torno da aula que conecta essas decisões. **Às 08h30, quatro alunos e dois instrutores formam uma turma.** Cada perfil acompanha a mesma aula com informações próprias.

| Perfil | O que pode fazer |
|---|---|
| [Gestão](assets/screenshots/gestao.png) | Analisar pedidos, escalar instrutores, localizar aulas a finalizar e registrar presenças. |
| [Instrutor](assets/screenshots/minha-area.png) | Consultar a próxima turma, a escala do dia e o próprio saldo a receber. |
| [Aluno ou responsável](assets/screenshots/portal.png) | Alternar entre perfis vinculados, solicitar horários, responder a contrapropostas e conferir o histórico. |

### Quando só a filha vai surfar

Marina e a filha, Lia, têm uma aula juntas. Para a próxima, Marina quer reservar uma vaga **só para Lia**. O formulário começa sem participantes marcados. Marina seleciona a filha e confere como a aula será paga antes de enviar o pedido para análise da escola.

<p align="center">
  <a href="assets/screenshots/portal-family.png"><img src="assets/screenshots/portal-family.png" width="44%" alt="Pedido familiar com apenas Lia selecionada como participante"></a>
  <a href="assets/screenshots/portal-history.png"><img src="assets/screenshots/portal-history.png" width="44%" alt="Histórico de Marina com três aulas realizadas"></a>
</p>

No pacote de 12 aulas da família, há **7 créditos disponíveis, 2 reservados e 3 utilizados**. Reservar a vaga e consumir o crédito são etapas separadas. Essa diferença faz sentido quando alguém precisa cancelar.

### Da praia à recepção

No celular, a equipe consulta as próximas aulas. Em uma tela maior, a gestão compara turmas lado a lado. Se a quantidade de alunos por instrutor ultrapassar a sugestão da escola, a Agenda sinaliza a pendência sem bloquear um agendamento válido.

![Agenda em tela grande com quatro turmas, instrutores e situações de confirmação](assets/screenshots/desktop.png)

[Agenda no celular](assets/screenshots/agenda.png) · [Busca de alunos](assets/screenshots/alunos.png) · [Pacotes e avulsas](assets/screenshots/pacotes.png)

### Financeiro e Guardaria

O Financeiro separa vendas, recebimentos, remunerações e repasses. Na Guardaria, **dez pranchas a R$ 50** projetam uma média de R$ 500 mensais se a ocupação se mantiver. Com três mensalidades de janeiro pagas antecipadamente, restam **R$ 350 a receber em janeiro**. As antecipações continuam compondo a receita daquele mês.

<p align="center">
  <a href="assets/screenshots/financeiro.png"><img src="assets/screenshots/financeiro.png" width="44%" alt="Vendas, recebimentos, remunerações e saldos da escola em dezembro"></a>
  <a href="assets/screenshots/guardaria.png"><img src="assets/screenshots/guardaria.png" width="44%" alt="Dez pranchas armazenadas, projeção mensal e valores a receber por mês"></a>
</p>

O instrutor pode localizar a prancha e ampliar sua foto sem acessar contatos, pagamentos ou dívidas do cliente. O backend entrega somente os dados operacionais autorizados para consulta.

## Decisões de engenharia

**E se alguém finalizar a aula errada?** A finalização pode consumir créditos, gerar cobrança e registrar remuneração. Implementei a reversão em uma única transação. O sistema identifica os efeitos daquele ciclo e preserva pagamentos independentes. Um recebimento lançado por engano na finalização pode ser corrigido sem simular uma saída de caixa. Se uma mudança posterior impedir a reversão segura, a gestão recebe uma explicação e a operação inteira é interrompida.

**E se o pedido vencer com a tela aberta?** A interface se atualiza no prazo. Ao receber uma decisão, o servidor confere o vencimento mesmo que a rotina agendada ainda não tenha rodado. No reagendamento, vale o início do novo horário proposto. No cancelamento, a gestão pode decidir até o fim da aula original, desde que ela continue elegível.

<details>
<summary><strong>Tecnologias, permissões e confiabilidade</strong></summary>

- **Interface** · React, TypeScript, Vite e Tailwind CSS. PWA instalável com temas claro e escuro, navegação móvel e notificações Web Push que abrem a tela correspondente.
- **Backend** · Supabase Auth, PostgreSQL, políticas de acesso por linha, funções de banco, Storage privado e Edge Functions. As permissões de cada perfil valem também para os dados retornados.
- **Consistência** · Verificação de versões, bloqueios transacionais e operações idempotentes protegem contra alterações concorrentes e envios repetidos. Uma fila separa a entrega das notificações das decisões operacionais.
- **Publicação** · Ambientes separados de homologação e produção, builds reproduzíveis, conferência dos arquivos por hash, validação após publicação e versão anterior disponível para retorno.

</details>

<details>
<summary><strong>Como validei a versão estável</strong></summary>

A candidata passou nos **187 testes automatizados de 16 arquivos** selecionados para a regressão. Combinei Vitest e Testing Library com ensaios SQL isolados e automação de navegador. A cobertura incluiu vínculos familiares, vendas, solicitações, permissões e atualização do PWA. A gestão também homologou o produto em aparelho físico.

Validei a recuperação em separado. Uma cópia externa cifrada foi baixada e restaurada em ambiente isolado, com **17 controles aprovados**. A primeira restauração com fotografias reais de pranchas segue em acompanhamento.

</details>

## Minha atuação

Participei do levantamento das necessidades da escola e conduzi o desenho dos fluxos móveis, a implementação full-stack, as validações de integridade, os testes e as publicações. O uso em campo orientou decisões como a seleção explícita dos participantes e a reversão segura de uma finalização.

[Juan Vieira](https://github.com/juanbvdev) · Desenvolvedor de software
