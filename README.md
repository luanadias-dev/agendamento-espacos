# Agendamento de Espaços

Sistema para agendar os espaços multimídia da escola (salas, laboratórios, projetores).
Página única hospedada no GitHub Pages, com login e dados no Firebase.

## Perfis
| Perfil | O que pode fazer |
|---|---|
| **Administrador** | Tudo: cadastra espaços, aprova professores, muda perfis, reserva, edita e cancela qualquer reserva |
| **Direção / Vice-direção / Supervisão** | Reserva em qualquer mês, edita e cancela qualquer reserva, vincula professores às turmas |
| **Professor(a)** | Reserva só no mês corrente e cancela as próprias reservas |

## Cadastro e login (versão 1.2)
- O(a) professor(a) se cadastra com **nome completo, MASP, e-mail e uma senha criada por ele(a)** (mínimo 8 caracteres).
- O MASP é conferido na **Lista oficial** (aba do administrador, importada da secretaria): o MASP precisa estar na lista, com o mesmo primeiro nome e último sobrenome, e só pode ser usado em um cadastro. A conferência é feita pelas regras do Firebase.
- Depois do cadastro, a pessoa recebe um link para **confirmar o e-mail**. Sem confirmar, não entra.
- O acesso é liberado pelo administrador, ou automaticamente se a opção *Aprovar automaticamente* estiver ligada na aba Lista oficial.
- Login com **e-mail e senha**. O link *Esqueci minha senha* envia um e-mail para criar uma nova senha.
- **Contas antigas** (usuário `nome.sobrenome` + MASP) continuam entrando do jeito antigo uma última vez: o sistema pede o e-mail e uma nova senha, confere o MASP na lista (professores) e envia um link de confirmação. Depois disso, o login passa a ser o e-mail.

## Calendário Escolar e novo visual (versão 1.6)
- Novos perfis **Direção** e **Vice-direção**, com as mesmas permissões da Supervisão no agendamento. O administrador define o perfil na aba **Usuários**.
- Administrador, Direção, Vice-direção e Supervisão também editam o **Calendário Escolar** (repositório `calendario-escolar`), que usa os mesmos logins.
- O `firestore.rules` ganhou as coleções `calendarioEventos` e `calendarioConfig`, com leitura aberta e edição só pela gestão. **Publique o arquivo novo no Firebase.**
- Visual em tons pastel, no mesmo estilo do Calendário.

## Excluir cadastro (versão 1.5)
- Na aba **Usuários**, o administrador usa o botão *Excluir*: o perfil é apagado, o MASP fica livre e as reservas de hoje em diante são canceladas (com as vagas e travas). As reservas passadas ficam no histórico.
- A conta de login (Firebase Authentication) continua existindo, porque no plano gratuito só o console do Firebase pode apagá-la. Ela só atrapalha se a pessoa quiser se cadastrar de novo com o mesmo e-mail: nesse caso, apague-a em Firebase › Authentication › Usuários.
- Se as regras do Firestore não permitirem apagar o perfil, a conta fica **bloqueada** (mesmo efeito de *Liberar MASP*).

## Horários (configuráveis em `CONFIG` no index.html)
- **Manhã:** 6 aulas de 50 min a partir das 07:00, recreio 09:30–09:50
- **Tarde:** 6 aulas de 50 min a partir das 13:10, recreio 15:40–16:00
- **Noite:** 4 aulas de 45 min a partir das 19:00, recreio 20:30–20:50
- Dias letivos: segunda a sexta

## Turmas e limite mensal
- O administrador cadastra as turmas de cada turno na aba **Turmas**.
- A supervisão (ou o administrador) vincula cada professor(a) às suas turmas na aba **Professores**.
- Ao reservar, o(a) professor(a) só vê as turmas vinculadas a ele(a) no turno daquele horário. Sem turma vinculada, não consegue reservar.
- Cada professor(a) pode fazer no máximo **4 reservas por mês para a mesma turma**. Cancelar uma reserva libera a vaga. O limite não vale para a supervisão nem para o administrador.
- O limite é garantido pelas regras do Firebase, não só pela página: cada reserva de professor(a) ocupa uma "vaga" numerada de 1 a 4 (coleção `vagas`), com ID fixo `professor_turma_mês_número`. Como não existe a vaga 5, a quinta reserva é recusada pelo servidor.
- Para mudar o limite, altere **os dois**: `limiteMensalPorTurma` no `CONFIG` do index.html e a função `LIMITE()` no `firestore.rules`.

## Instalação
0. **Português nos e-mails (opcional):** em Firebase › Authentication › Modelos, ajuste o nome do remetente para "Agendamento de Espaços" e confira os textos dos e-mails de verificação, redefinição de senha e alteração de e-mail.
1. **Regras do Firestore:** Firebase › Firestore › aba *Regras*, apague tudo, cole o conteúdo de `firestore.rules` e clique em *Publicar*.
2. **GitHub:** crie o repositório `agendamento-espacos` (público), envie o `index.html` e ative *Settings › Pages › Deploy from a branch › main / (root)*.
3. **Primeiro administrador:** no Firebase › Firestore, crie a coleção `listaOficial` com um documento cujo ID é o seu MASP (só números) e os campos `nome` (seu nome completo) e `chave` (primeiro nome e último sobrenome, minúsculo e sem acentos, ex.: `luana dias`). Acesse o site, clique em *Solicitar cadastro*, cadastre-se e confirme o e-mail. Depois, no Firestore › coleção `usuarios`, abra o seu documento e altere
   - `role` → `admin`
   - `status` → `aprovado`

   Saia e entre de novo no site. A partir daí, aprovações e perfis são feitos pela aba **Usuários**.
4. Na aba **Espaços**, cadastre os espaços ou use o botão *Cadastrar os espaços de exemplo*.
5. Na aba **Turmas**, cadastre as turmas de cada turno. Sem turmas não é possível reservar.

## Estrutura dos dados (Firestore)
- `usuarios/{uid}`: nome, email, masp, chave, role, status, turmas (lista de IDs de turmas vinculadas). Contas antigas têm `usuario`
- `listaOficial/{masp}`: nome, chave. Lista da secretaria, só o administrador vê
- `maspUsados/{masp}`: uid. Garante um cadastro por MASP
- `config/geral`: aprovacaoAutomatica
- `espacos/{id}`: nome, ativo
- `turmas/{id}`: nome, turno, ativo
- `reservas/{espacoId_data_turno_aula}`: o ID único garante que cada horário só tenha uma reserva. Reservas de professor(a) têm também `vaga` e `vagaId`
- `vagas/{uid_turmaId_mes_numero}`: uid, turmaId, mes, k, reservaId. Controla o limite mensal por turma

---
Desenvolvido por **Iolux** · © 2026 Luana Dias. Todos os direitos reservados.
