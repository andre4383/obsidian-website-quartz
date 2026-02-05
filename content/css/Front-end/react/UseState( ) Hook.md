---
tags:
  - react
date: 2026-02-03
description:
---
> ### O hook useState permite que você adicione um estado local a componentes funcionais. 

Ele retorna um array com duas posições -> O **estado Atual** e uma **função para atualizá-lo**. 
```
import { useState } from "react";

function Contador() {
	const [contador, setContador] = useState(0);
	
	return(
		<div>
			<p> Você clicou {contador} vezes </p>
			<button onClick={() => setContador(contador + 1)}
			Clique aqui
			</button>
		</div>
		);
	}

export default Contador;
```

- **useState(0)** -> inicializa o estado Contador com o valor 0.
- **setContador** -> É usada para atualizar o estado quando o botão é clicado.

