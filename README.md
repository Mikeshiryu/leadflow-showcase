<a href="https://mikeshiryu.github.io/leadflow-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="LeadFlow. Cada contato novo já chega com vendedor"></a>

# LeadFlow

Entrou mensagem no WhatsApp, o LeadFlow escolhe quem atende, respeita o limite de cada vendedor e mostra ao vivo quem está esperando resposta.

**[Abrir a demonstração](https://mikeshiryu.github.io/leadflow-showcase/demo/)** | [A história no site](https://mikeshiryu.github.io/projetos/leadflow/)

Sistema do chatPro, onde trabalho. O código é da empresa e fica fechado. A demonstração usa dados fictícios.

<a href="https://mikeshiryu.github.io/leadflow-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: LeadFlow, com dados fictícios"></a>

## O caminho de um contato

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-leadflow-celular.svg">
    <img src="./assets/readme/fluxo-leadflow.svg" width="100%" alt="Caminho do dado em LeadFlow. 1, WhatsApp: contato novo na fila. 2, Porteiro: descarta o aviso repetido. 3, Trava: um contato por vez, dentro do banco. 4, Vendedor: no limite, é a vez, já atendeu. 5, Painel: atualiza sozinho por WebSocket.">
  </picture>
</p>

## Decisões técnicas

| Escolhi | Em vez de | Porque |
|---|---|---|
| Trava do PostgreSQL por número de WhatsApp | Travar a linha do vendedor | A ordem fica exata, e números diferentes seguem em paralelo |
| Chamar a plataforma fora da transação | Esperar a resposta com a trava na mão | O banco não espera a rede. Se a chamada falha, a reserva volta |
| Descartar aviso repetido por identificador | Limpar a contagem depois | O número já nasce certo |
| Mandar para o menos ocupado quando todos estão no limite | Deixar o contato na fila | Contato sem dono custa mais que vendedor ocupado |
| WebSocket no painel | Recarregar de tempos em tempos | O líder vê a espera na hora em que ela acontece |

## Um pedaço por dentro

A plataforma pode avisar da mesma mensagem mais de uma vez. O porteiro guarda cada identificador por um minuto e ignora o que já viu.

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

Exemplo escrito para este README. O código do sistema é fechado.

## Do que é feito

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

| <img src="./assets/readme/tela-dashboard.png" width="100%" alt="Funil, ranking e metas atualizados ao vivo"> | <img src="./assets/readme/tela-leads.png" width="100%" alt="Cada contato com situação, responsável e tempo de resposta"> |
|---|---|
| Funil, ranking e metas atualizados ao vivo | Cada contato com situação, responsável e tempo de resposta |

| <img src="./assets/readme/tela-departamentos.png" width="100%" alt="A regra de cada fila e quem recebe o próximo"> | <img src="./assets/readme/tela-nivel.png" width="100%" alt="Nível, sequência e conquistas de cada vendedor"> |
|---|---|
| A regra de cada fila e quem recebe o próximo | Nível, sequência e conquistas de cada vendedor |

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
