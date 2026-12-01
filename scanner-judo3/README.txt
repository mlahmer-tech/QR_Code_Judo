JUDO 3.0 — SCANNER CAMÉRA AUTONOME
================================

Statut de livraison
------------------
Le scanner est publié, accessible en HTTPS et activé dans Judo 3.0 :
https://mlahmer-tech.github.io/QR_Code_Judo/scanner-judo3/

La propriété Apps Script J3_SCANNER_URL est renseignée. Après actualisation de
l'application, « Scan en direct » ouvre correctement la fenêtre du scanner.

Publication des fichiers :
Commit : 000e4b9261c77837742e440d07e0cb568f1c9458
GitHub Pages : https://github.com/mlahmer-tech/QR_Code_Judo/actions/runs/46755909927
Résultat du déploiement : succès.

Le parcours photo du scanner externe a été vérifié de bout en bout : sélection
d'un PNG QR fictif, décodage local, fermeture de la fenêtre après réception et
retour dans la fiche « Nouvelle inscription » de Judo 3.0 avec l'identité, le
club, le sexe, la naissance et la catégorie attendus. Aucune inscription n'a
été enregistrée ; la compétition reste vide avec pesée ouverte.

La caméra vidéo physique d'un iPhone/iPad reste à vérifier. Le parcours photo
intégré directement dans l'iframe Google n'a pas été validé : le sélecteur de
fichier automatisé avait expiré. Cette limite est distincte du parcours photo
du scanner externe, qui a réussi.

Contenu du dossier à publier
---------------------------
Déposer ensemble, dans un dossier scanner-judo3 du site statique retenu :

  scanner-judo3/index.html
  scanner-judo3/jsQR.js
  scanner-judo3/LICENSE-jsQR.txt

index.html charge exclusivement ./jsQR.js. Utiliser la version jsQR conservée
avec les sources et sa licence intégrale, sans remplacer ce fichier par un lien
vers un CDN. Aucun jeton, secret, accès Drive ou donnée de compétition n'est
nécessaire dans ce dossier.

Republication ou réinstallation depuis le dépôt QR existant
----------------------------------------------------------
1. Utiliser un compte ayant le droit d'écrire dans le dépôt et consulter sa
   configuration Pages pour identifier la branche et le répertoire publiés.
2. Ajouter le dossier scanner-judo3 à cet emplacement, sans remplacer le
   générateur QR déjà présent.
3. Publier le commit par la méthode habituelle du dépôt et attendre la fin du
   déploiement Pages.
4. Ouvrir l'adresse HTTPS réellement retournée par Pages, suivie du chemin
   scanner-judo3/. Ne pas supposer que le nom du dépôt suffit à déduire le lien.
5. Vérifier que index.html et jsQR.js chargent correctement. Ouvert directement,
   le scanner doit afficher « Ouvre le scanner depuis Judo 3.0 » et désactiver
   caméra/photo : c'est le comportement attendu sans écran parent.
6. Dans les propriétés du script Apps Script Judo 3.0, renseigner la propriété
   facultative J3_SCANNER_URL avec cette adresse vérifiée, puis actualiser
   l'application et ouvrir le scanner depuis l'écran de pesée pour la recette.
   L'adresse doit être sous le préfixe HTTPS autorisé :
   https://mlahmer-tech.github.io/QR_Code_Judo/scanner-judo3/
   Ne pas ajouter de paramètres ni de fragment : l'interface crée les
   paramètres de retour pour chaque ouverture. Tant que la page n'est pas
   publiée et testée, laisser cette propriété absente ; le scanner reste
   désactivé dans l'application. Modifier project.json seul ne l'active pas.

Contrat avec l'application parent
--------------------------------
À partir d'une action explicite de l'utilisateur, l'application ouvre une
fenêtre en conservant window.opener, avec les paramètres suivants :

  origin : location.origin de l'écran Apps Script
  nonce  : valeur aléatoire dédiée à cette ouverture, de 16 à 128 caractères,
           composée uniquement de lettres ASCII, chiffres, _ et -

Exemple de construction, sans donnée de judoka :

  const url = new URL(scannerUrl);
  url.searchParams.set('origin', location.origin);
  url.searchParams.set('nonce', nonce);
  const popup = window.open(url.toString(), 'judo-scanner');

Ne pas utiliser noopener ou noreferrer pour cette fenêtre : le retour repose
sur la référence de l'écran parent. La page scanner définit elle-même une
politique Referrer-Policy no-referrer pour ses ressources.

Le scanner accepte uniquement une origine HTTPS canonique égale à
https://script.google.com ou à une origine dont le nom d'hôte se termine
exactement par .googleusercontent.com. Les ports non standards, identifiants,
chemins, paramètres et fragments d'origine sont refusés.

Après lecture d'un QR reconnu, le scanner transmet exclusivement :

  { type: 'judo-qr', text: contenuDuQr, nonce: nonceReçu }

via window.opener.postMessage(message, origineParentExacte).

Le parent vérifie TOUS les éléments avant de traiter la fiche :

  event.source === popup
  event.origin === new URL(scannerUrl).origin
  event.data.type === 'judo-qr'
  event.data.nonce === nonceAttendu
  typeof event.data.text === 'string'
  event.data.text.length <= 4096

Le parent consomme le nonce après acceptation, vérifie le QR par le moteur métier
et affiche la fiche avant enregistrement de la pesée. Il peut confirmer la
réception au scanner :

  event.source.postMessage(
    { type: 'judo-qr-ack', nonce: nonceAttendu },
    event.origin
  );

Le scanner n'affiche « Fiche reçue » qu'après cet accusé conforme. Sans accusé,
il affiche seulement « QR envoyé » et permet de renvoyer le même message.

Lecture et confidentialité
--------------------------
- La caméra démarre après un appui sur « Activer la caméra ».
- La caméra arrière est préférée ; une caméra disponible peut être utilisée.
- BarcodeDetector est utilisé s'il sait lire les QR ; jsQR assure le repli.
- Le bouton photo ouvre la caméra native ou le sélecteur d'images du système.
- Les pixels sont traités localement. Aucune photo ni contenu de QR n'est envoyé
  à un service, inscrit dans l'URL, persisté ou ajouté aux journaux.
- Les pistes caméra sont arrêtées à la lecture, à la pause, quand la page est
  masquée et quand elle est quittée.
- Les identités sont affichées avec textContent, jamais comme du HTML.
- Les formats du générateur GitHub, à cinq champs, et son ancien format à quatre
  champs sont reconnus. Le format historique Drive à ordre différent nécessite
  un choix explicite dans l'application et n'est pas transféré automatiquement.

Recette réalisée et contrôles sur téléphone
-------------------------------------------
Réalisé : accès direct sans parent bloqué, ouverture depuis Judo 3.0, sélection
d'une image QR fictive, retour dans la bonne fiche et absence d'enregistrement
automatique. La preuve détaillée figure dans le paquet de sources Judo 3.0 :
qa/scanner-browser-acceptance.json.

Sur les appareils utilisés en compétition, vérifier encore le flux caméra
physique et les cas suivants ; le succès du parcours photo ne les remplace pas.

1. Ouvrir le scanner depuis la pesée et autoriser la caméra.
2. Scanner un QR fictif à cinq champs ; vérifier l'identité, le club et le retour
   dans la fiche. La pesée ne doit pas être enregistrée automatiquement.
3. Refaire le test avec un ancien QR sans naissance ; conserver ou demander la
   naissance dans la fiche.
4. Tester une photo, un refus d'autorisation caméra, une photo sans QR et un QR
   contenant une simple URL.
5. Mettre la page en arrière-plan ; vérifier l'arrêt du témoin caméra.
6. Fermer l'écran parent puis essayer un retour ; le scanner doit indiquer que
   l'écran de pesée n'est plus disponible.
7. Tester l'accès direct au scanner sans paramètres et avec une origine tierce :
   la lecture doit rester désactivée.
8. Vérifier qu'un message d'une autre fenêtre, d'une autre origine ou avec un
   nonce différent n'est pas accepté par le parent.

Vérifications automatisées disponibles
-------------------------------------
Depuis les sources de Judo 3.0 :

  node --test tests/scanner.test.cjs

Ces tests couvrent les origines, le nonce, les formats QR, l'accusé de réception
et l'absence de transport réseau/persistance dans le scanner. Ils ne remplacent
pas un essai réel de la caméra et du retour de fenêtre sur les appareils visés.
