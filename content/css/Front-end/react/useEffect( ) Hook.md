---
tags:
  - react
date: 2026-02-03
description:
---
> [!NOTE]
> O hook **useEffect** permite que você execute efeitos colaterais em componentes funcionais. 

Efeitos colaterais seria como realizar uma chamada de API, interagir com o DOM diretamente ou até ouvir eventos. 

### Utilizações
Ou seja ele diz para o react FAÇA ALGUMA COISA QUANDO:
- O componente re-renderizar
- quando o componente montar
- ou quando o estado de algum componente muda

1. Event Listeners
2. DOM manipulation
3. Subscriptions (real-time updates)
4. Fetching Data from an API
5. Clean up when a component unmounts

#### Estrutura
```
useEffect(function, [dependencias]) ou useEffect(() => {}, [])
```

Você muitas vezes vai usar o useEffect junto com o [[UseState( ) Hook]]