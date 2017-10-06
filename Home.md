Welcome to the Toast wiki!

Why do you do:

```
if( !this.messages[ message ] ) this.messages[ message ] = Object.create( this.ToastMessage, {
            insertion: { value: { el: this.els.container } }
        } ).constructor()

        return this.messages[ message ].showMessage( type, message )
``` ?
