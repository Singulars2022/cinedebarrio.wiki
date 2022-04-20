## Esenciales

[Fuente](https://vuejs.org/style-guide/rules-essential.html)

- Todos los componentes definidos como más de una palabra, ejemplo : ModalComponent.vue
- Las props nuevas deben tener una validación mínima (si os animáis, un validador, pero tampoco es obligatorio=:

```
props: {
  status: {
     type: String,
     required: true
  },
  errCode: {
     type: Number
  }
 
}
```

- Todos los v-for tienen que tener un :key 
- No se puede usar v-for y v-if juntos. Usar <template> o un computed property
- Usar scoped styles en todos los componentes