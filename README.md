<a href="https://mikeshiryu.github.io/leadflow-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="LeadFlow. O cliente chama e já tem vendedor para atender"></a>

# LeadFlow

Chegou mensagem no WhatsApp, o LeadFlow escolhe o vendedor da vez e passa a conversa para ele. O líder acompanha tudo na hora, inclusive quem ainda está esperando resposta.

**[Abrir a demonstração](https://mikeshiryu.github.io/leadflow-showcase/demo/)** | [Ler sobre ele no site](https://mikeshiryu.github.io/projetos/leadflow/)

Fiz este sistema no chatPro, onde eu trabalho. O código é da empresa e fica fechado, então aqui você encontra a demonstração, com dados inventados.

<a href="https://mikeshiryu.github.io/leadflow-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: LeadFlow, com dados fictícios"></a>

## O caminho de um contato

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-leadflow-celular.svg">
    <img src="./assets/readme/fluxo-leadflow.svg" width="100%" alt="Caminho do dado em LeadFlow. 1, WhatsApp: contato novo na fila. 2, Porteiro: descarta o aviso repetido. 3, Trava: um contato por vez, dentro do banco. 4, Vendedor: no limite, é a vez, já atendeu. 5, Painel: atualiza sozinho por WebSocket.">
  </picture>
</p>

## As escolhas que eu fiz

A trava fica no PostgreSQL, uma para cada número de WhatsApp. Com isso a ordem da fila não se perde, e um número não precisa esperar o outro.

Na hora de transferir a conversa, a trava já foi solta. A plataforma pode demorar para responder, e não faz sentido deixar o banco parado por causa disso. Se a transferência falhar, a vez do vendedor é devolvida.

Aviso repetido eu descarto logo na entrada, porque dá bem menos trabalho do que consertar a contagem depois.

Teve uma escolha que é mais de vendas do que de código. Quando todo mundo está no limite, o contato vai para o menos ocupado, porque acho pior deixar o cliente sem ninguém.

E o painel usa WebSocket. Quem lidera um time comercial não quer ficar atualizando a página para descobrir quem está esperando.

## Um pedaço do código

A plataforma às vezes avisa da mesma mensagem mais de uma vez. Esta função lembra de cada aviso por um minuto e ignora se ele aparecer de novo.

```ts
const vistos = new Map<string, number>();

export function repetido(id: string, agora = Date.now()): boolean {
  // o Map mantém a ordem de chegada: dá para parar no primeiro que ainda vale
  for (const [antigo, quando] of vistos) {
    if (agora - quando < 60_000) break;
    vistos.delete(antigo);
  }
  if (vistos.has(id)) return true;
  vistos.set(id, agora);
  return false;
}
```

Escrevi este exemplo só para o README, já que o código do sistema é fechado.

## Com o que foi feito

| Peça | Onde entra |
|---|---|
| Node, Express e TypeScript | Recebe os avisos, escolhe o vendedor e transfere |
| PostgreSQL e Prisma | Fila, histórico e a trava da distribuição |
| React e Recharts | Funil, ranking e metas |
| WebSocket | Painel ao vivo |
| Vitest | Mais de 400 testes automáticos |

<details>
<summary><b>Ver as telas</b></summary>
<br>

| <img src="./assets/readme/tela-dashboard.png" width="100%" alt="Funil, ranking e metas, atualizando ao vivo"> | <img src="./assets/readme/tela-leads.png" width="100%" alt="Todos os contatos, com quem ficou e quanto tempo esperou"> |
|---|---|
| Funil, ranking e metas, atualizando ao vivo | Todos os contatos, com quem ficou e quanto tempo esperou |

| <img src="./assets/readme/tela-departamentos.png" width="100%" alt="A regra de cada fila e quem é o próximo"> | <img src="./assets/readme/tela-nivel.png" width="100%" alt="O nível e as conquistas de cada vendedor"> |
|---|---|
| A regra de cada fila e quem é o próximo | O nível e as conquistas de cada vendedor |

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
