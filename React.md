This project leans heavily on **React**, Facebook's virtual DOM JS library. This allows for simplistic routing and complete separation of this project from the backend when coupled with promise-based HTTP requests.

Some commandments of React:

1. Thou shalt move state up wherever possible.
1. Thou shalt aggregate instead of inherit.
1. Thou shalt maximize component reusability.
1. Thou shalt `bind` in the parent constructor when passing callbacks as props.