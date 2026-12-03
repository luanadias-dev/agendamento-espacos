# Agendamento de Espaços

Sistema para agendar os espaços multimídia da escola (salas, laboratórios, projetores).
Página única hospedada no GitHub Pages, com login e dados no Firebase.

## Perfis
| Perfil | O que pode fazer |
|---|---|
| **Administrador** | Tudo: cadastra espaços, aprova professores, muda perfis, reserva, edita e cancela qualquer reserva |
| **Supervisão** | Reserva em qualquer mês, edita e cancela qualquer reserva |
| **Professor(a)** | Reserva só no mês corrente e cancela as próprias reservas |

Login: **usuário** `nome.sobrenome` (sem acentos) e **senha** = MASP.
Novos cadastros ficam *pendentes* até o administrador aprovar.

## Horários (configuráveis em `CONFIG` no index.html)
- **Manhã:** 6 aulas de 50 min a partir das 07:00, recreio 09:30–09:50
- **Tarde:** 6 aulas de 50 min a partir das 13:10, recreio 15:40–16:00
- **Noite:** 4 aulas de 45 min a partir das 19:00, recreio 20:30–20:50
- Dias letivos: segunda a sexta

## Turmas e limite mensal
- O administrador cadastra as turmas de cada turno na aba **Turmas**.
- Ao reservar, o(a) professor(a) escolhe uma turma do turno daquele horário.
- Cada professor(a) pode fazer no máximo **4 reservas por mês para a mesma turma** (`limiteMensalPorTurma` no `CONFIG`). Cancelar uma reserva libera a vaga. O limite não vale para a supervisão nem para o administrador.

## Instalação
1. **Regras do Firestore:** Firebase › Firestore › aba *Regras*, apague tudo, cole o conteúdo de `firestore.rules` e clique em *Publicar*.
2. **GitHub:** crie o repositório `agendamento-espacos` (público), envie o `index.html` e ative *Settings › Pages › Deploy from a branch › main / (root)*.
3. **Primeiro administrador:** acesse o site, clique em *Solicitar cadastro* e cadastre-se. Depois, no Firebase › Firestore › coleção `usuarios`, abra o seu documento e altere
   - `role` → `admin`
   - `status` → `aprovado`

   Saia e entre de novo no site. A partir daí, aprovações e perfis são feitos pela aba **Usuários**.
4. Na aba **Espaços**, cadastre os espaços ou use o botão *Cadastrar os espaços de exemplo*.
5. Na aba **Turmas**, cadastre as turmas de cada turno. Sem turmas não é possível reservar.

## Estrutura dos dados (Firestore)
- `usuarios/{uid}`: nome, usuario, role, status
- `espacos/{id}`: nome, ativo
- `turmas/{id}`: nome, turno, ativo
- `reservas/{espacoId_data_turno_aula}`: o ID único garante que cada horário só tenha uma reserva
