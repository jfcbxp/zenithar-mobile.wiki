Obs.: o método a seguir não dará resultado para React Native, porém no React para Web.

1 - Imports:

`import { GoogleAuthProvider, signInWithPopup } from 'firebase/auth';`

2 - Criar função no Context Provider:

`const signInWithGoogle = async () => {
    const provider = new GoogleAuthProvider()
    provider.addScope("https://www.googleapis.com/auth/contacts.readonly")
    provider.setCustomParameters({
      login_hint: "user@example.com",
    })
    const auth = firebaseAuth;
    signInWithPopup(auth, provider)
      .then(result => {
        const credential = GoogleAuthProvider.credentialFromResult(result)
        const token = credential?.accessToken
        const user = result.user
      })
      .catch(error => {
        const errorCode = error.code
        const errorMessage = error.message
        const email = error.customData.email
        const credential = GoogleAuthProvider.credentialFromError(error)
        Alert(errorCode,`${errorMessage} | ${email} | ${credential}`)
      })
  }`
