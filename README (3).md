# tp-10-10

<img width="385" height="687" alt="1" src="https://github.com/user-attachments/assets/71b762d9-0aa5-41e0-9e6c-d737720e6429" />
<img width="782" height="792" alt="2" src="https://github.com/user-attachments/assets/791b4062-e3f7-45e9-8e6c-090206298ec7" />
NavigationView correctement configurée avec setNavigationItemSelectedListener(this)

Affichage initial :

Si savedInstanceState == null → premier fragment (BlankFragment) affiché par défaut

L’élément de menu nav_fragment1 est coché

L’écran affiche bien “Fragment 1” (visible sur l’image)

Transactions de fragments :

Utilisation correcte de supportFragmentManager.beginTransaction()

Méthode .replace(R.id.content, fragment)

Appel de .commit()
