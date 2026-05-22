<body>
<h1>Découvrez le compilateur asm_cpp64 !</h1>
<ul>
<h2>Prise en main :</h2>
<li><strong>choix 1 : téléchargez le fichier asm_cpp64.exe et l'ensemble des dll fournit, puis allez sur le site de <a href="https://www.keystone-engine.org/" style="color:red;" >keystone</a> (l'auteur de ce dépôt et des codes internes n'a aucune liaison avec ce développement de code assembleur et tout les droit leurs sont réservé sur leur assembleur)</strong></li>
<li><strong>choix 2 : téléchargez le fichier asm_cpp64.cpp et le fichier pe_gen_window64.hpp et keystone ou un autre assembleur qui convertie du code asm en bit valide pour windows 64 bits (car la structure du PE construit par pe_gen_window64.hpp n'est valide que pour du 64 bits) et utilisé votre compilateur C++ préféré</strong></li>
</ul>
<ul>
<h2>Les commandes de compilation (depuis le cmd dans le même répertoire que les fichiers, sinon icone et dépendance doivent être en chemin absolu) :</h2>
<li><code>asm_cpp64 &lt;source.asm> &lt;output.exe> [--see_all_exception] [--cmd/--gui] [--debug] [--no_test_code] [--dll]</code> représente les paramètres à fournir et est affiché lorsque l'on appel l'exécutable sans argument (ou avec <code>--info</code>).</li>
<li><code>source.asm</code> est l'emplacement d'un fichier d'instruction assembleur et du contenu de l'exécutable autour du code machine, un message : <code>WARNING : le fichier source.asm ne commence pas par ASM64CPP !</code> peut s'afficher pour prévenir que le code assembleur à une forme bien spécifique attendu et l'absence de <code>ASM64CPP</code> au début du fichier permet de penser que le fichier fournit n'est pas compatible.</li>
<li><code>output.exe</code> est le nom du fichier de destination de la compilation (avec chemin absolu possible) et doit finir par .exe car n'est pas mi par défaut.</li>
<li><code>--cmd</code> permet d'afficher le cmd lors de l'exécution du fichier. Sinon par défaut, le fichier est en <code>--gui</code> donc cette argument n'est pas obligatoire.</li>
<li><code>--debug</code> affiche les messages d'information du lecteur fichier.</li>
<li><code>--see_all_exception</code> affiche les messages d'exception du générateur de code exécutable api à un moment t (exception qui ne sont pas fatale car elles peuvent être résolu plus tard).</li>
<li><code>--no_test_code</code> désactive le test du code avant la compilation du code global. Cela accélère légèrement le temps de compilation mais ne permet pas d'expliquer les erreurs reçu si il y en a. Cette option est donc déconseillé.</li>
<li><code>--dll</code> permet de compiler en fichier de type .dll, la fonction en point d'entré par défaut est donc une instance de dll : BOOL WINAPI DllMain( HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved );</li>
<li><code>terminate called after throwing an instance of 'std::runtime_error'
  what():  ks_asm failed</code> cette erreur qui est une erreur du code asm de keystone survient parfois sans raison, si cette erreur apparraît une fois, relancer la commande. Si elle survient encore, alors il y a réellement une erreur. (normalement, elle est visible avec un signalement <code>[ASM ERROR] function: name | line: number | content: instruction</code>)</li>
</ul>

<h1>Le fichier .asm : ensemble des instructions</h1>

<ul>
<h2>Information globale :</h2>
<li>Le fichier assembleur ce compose de différentes sections, comme le fait réellement windows dans les fichiers exécutables, le contenu entre le fichier assembleur et l'exécutable se retrouve donc sous la même forme</li>
<li>asm_cpp64 ne prend en charge que 4 sections actuellement qui sont réellement nécessaire pour la construction de .exe (ne permet pas de créer des .dll actuellement car la structure de départ du fichier est différente et il faut une section d'exportation des fonction <u>.edata</u> qui n'est pas disponible).</li>
<li><u>.data</u> est la section qui contient les données de l'exécutable : octets sur une taille indéterminée qui peut contenir du texte en différents encodages, des nombres sous toutes formes, de l'hexadécimale ...</li>
<li><u>.idata</u> est la section qui contient les noms des fonctions et des dll a appeler depuis un ensemble de dll de microsoft ou non (il faut aumoins utilisé les dll de microsoft comme msvcrt.dll pour des printf dans la console par exemple).</li>
<li><u>.rsrc</u> est la section de détail de microsoft mais n'est pas nécessaire pour l'exécutable, elle contient la version, l'icone ou des boîtes de dialogues appelé par le code entre autre.</li>
<li><u>.text</u> est la section qui contient l'ensemble du code machine compilé en x80_64 (donc sous forme binaire, fait par keystone) dans différentes fonctions.</li>
</ul>
</body>