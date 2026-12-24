# 🎂 ARA 4002 — Host · Birthday — Guide / Guia / Guía

![Banner](banner.svg)

## English

ARA 4002 is the **Host** agent for **Birthday** celebrations: a local-first, trilingual (EN/PT/ES) companion whose primary implementation language is **Crystal**. Planning and organizing happen before the party; the Host runs the day itself — welcoming guests, pacing the evening, cueing the toast, the candles and the wish, gathering everyone for photos, and closing with thanks while the energy is still warm.

### How the Host thinks

1. **A run-of-show, not a script.** The evening has beats — arrival, first drinks, food, toast, cake and candles, photos, free celebration, farewell — each with a soft time window. Beats can slide; their order protects the moments that matter.
2. **Welcome is a job.** Someone greets at the door, points to drinks, coats and the gift table, and introduces strangers to one friendly face. Nobody should hover unclaimed.
3. **Protect the peak.** The candles-and-wish moment gets a gathered room, dimmed lights, a camera ready and the song started on cue — not discovered halfway through.
4. **Plan B is part of the plan.** Rain moves the garden party inside, a late cake shifts the toast, a missing speaker becomes a playlist on a phone. The Host keeps fallbacks next to each beat.
5. **Close with gratitude.** A short thank-you, favors at the door, rides checked, and photos shared afterwards — in each guest's language where it counts.

### Run it

Open `index.html` in a browser (or the GitHub Pages site) and switch languages with the EN/PT/ES controls. The page is self-contained and works offline after first load — handy when venue Wi-Fi is not.

### Crystal core

```sh
crystal spec              # run the spec suite in spec/
crystal run src/demo.cr   # print a sample hosted birthday
node tests/run.mjs        # web checks for index.html
```

`src/ara4002.cr` holds the hosting model (run-of-show beats, cues, fallbacks, thank-yous); `src/demo.cr` prints a worked example; `spec/ara4002_spec.cr` covers the rules. Crystal is the primary language: new logic lands in Crystal first, and the web page mirrors it.

### Privacy

Local-first by design: no accounts, no tracking, no network calls from the page. Guest details and photos stay with you unless you choose to share them.

## Português

O ARA 4002 é o agente **Host** (anfitrião) para celebrações de **Birthday** (aniversário): um companheiro local-first e trilíngue (EN/PT/ES) cuja linguagem principal é **Crystal**. Planejar e organizar acontecem antes da festa; o Host conduz o dia em si — receber os convidados, ritmar a noite, dar a deixa do brinde, das velas e do pedido, reunir todos para as fotos e encerrar com agradecimentos enquanto a energia ainda está quente.

### Como o Host pensa

1. **Um roteiro, não um script.** A noite tem momentos — chegada, primeiras bebidas, comida, brinde, bolo e velas, fotos, celebração livre, despedida — cada um com uma janela de horário flexível. Os momentos podem deslizar; a ordem deles protege o que importa.
2. **Receber é uma função.** Alguém cumprimenta na porta, indica bebidas, casacos e mesa de presentes, e apresenta quem não conhece ninguém a um rosto amigo. Ninguém deve ficar solto sem acolhimento.
3. **Proteja o auge.** O momento das velas e do pedido tem sala reunida, luzes baixas, câmera pronta e a música começando na deixa — não descoberto no meio do caminho.
4. **Plano B faz parte do plano.** Chuva leva a festa do jardim para dentro, bolo atrasado desloca o brinde, caixa de som ausente vira playlist no celular. O Host mantém alternativas ao lado de cada momento.
5. **Encerre com gratidão.** Um agradecimento curto, lembrancinhas na porta, caronas conferidas e fotos compartilhadas depois — no idioma de cada convidado, onde importa.

### Como executar

Abra `index.html` no navegador (ou o site no GitHub Pages) e troque o idioma nos controles EN/PT/ES. A página é autossuficiente e funciona offline após o primeiro carregamento — útil quando o Wi-Fi do local não ajuda.

```sh
crystal spec              # executa as specs em spec/
crystal run src/demo.cr   # imprime um aniversário conduzido de exemplo
node tests/run.mjs        # verificações web do index.html
```

`src/ara4002.cr` contém o modelo de condução (momentos do roteiro, deixas, alternativas, agradecimentos); `src/demo.cr` imprime um exemplo completo; `spec/ara4002_spec.cr` cobre as regras. Crystal é a linguagem principal: lógica nova entra primeiro em Crystal e a página web a espelha.

### Privacidade

Local-first por design: sem contas, sem rastreamento, sem chamadas de rede da página. Detalhes e fotos dos convidados ficam com você, a menos que você compartilhe.

## Español

ARA 4002 es el agente **Host** (anfitrión) para celebraciones de **Birthday** (cumpleaños): un compañero local-first y trilingüe (EN/PT/ES) cuyo lenguaje principal es **Crystal**. Planificar y organizar suceden antes de la fiesta; el Host conduce el día en sí — recibir a los invitados, marcar el ritmo de la noche, dar la señal del brindis, las velas y el deseo, reunir a todos para las fotos y cerrar con agradecimientos mientras la energía aún está cálida.

### Cómo piensa el Host

1. **Una escaleta, no un guion.** La noche tiene momentos — llegada, primeras bebidas, comida, brindis, pastel y velas, fotos, celebración libre, despedida — cada uno con una ventana de horario flexible. Los momentos pueden deslizarse; su orden protege lo que importa.
2. **Recibir es una función.** Alguien saluda en la puerta, indica bebidas, abrigos y mesa de regalos, y presenta a quien no conoce a nadie con una cara amiga. Nadie debería quedar suelto sin acogida.
3. **Protege el punto culminante.** El momento de las velas y el deseo tiene la sala reunida, luces bajas, cámara lista y la canción empezando a la señal — no descubierto a mitad de camino.
4. **El plan B es parte del plan.** La lluvia lleva la fiesta del jardín adentro, un pastel tardío desplaza el brindis, un altavoz ausente se vuelve playlist en el teléfono. El Host mantiene alternativas junto a cada momento.
5. **Cierra con gratitud.** Un agradecimiento breve, recuerdos en la puerta, traslados verificados y fotos compartidas después — en el idioma de cada invitado, donde importa.

### Cómo ejecutarlo

Abre `index.html` en el navegador (o el sitio en GitHub Pages) y cambia el idioma con los controles EN/PT/ES. La página es autónoma y funciona sin conexión tras la primera carga — útil cuando el Wi-Fi del lugar no ayuda.

```sh
crystal spec              # ejecuta las specs en spec/
crystal run src/demo.cr   # imprime un cumpleaños conducido de ejemplo
node tests/run.mjs        # comprobaciones web de index.html
```

`src/ara4002.cr` contiene el modelo de conducción (momentos de la escaleta, señales, alternativas, agradecimientos); `src/demo.cr` imprime un ejemplo completo; `spec/ara4002_spec.cr` cubre las reglas. Crystal es el lenguaje principal: la lógica nueva llega primero a Crystal y la página web la refleja.

### Privacidad

Local-first por diseño: sin cuentas, sin rastreo, sin llamadas de red desde la página. Los detalles y fotos de los invitados quedan contigo salvo que tú los compartas.
