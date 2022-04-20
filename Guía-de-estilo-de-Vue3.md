## Esenciales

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