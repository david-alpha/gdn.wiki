# Explication pas à pas de la méthode `dashboardAdmin`

Ce document explique en détail le fonctionnement de la méthode `dashboardAdmin` dans un contrôleur Symfony. Cette méthode est typiquement utilisée dans un tableau de bord administrateur pour récupérer différentes notes selon plusieurs critères.

---

## 1. Accès restreint à l'action

```php
#[IsGranted('ROLE_ADMIN')]
Cet attribut PHP 8 protège la méthode : seuls les utilisateurs ayant le rôle ROLE_ADMIN peuvent y accéder. Symfony vérifie les droits via le système de sécurité.

2. Définition de la route

#[Route('/dashboardAdmin', name: 'app_dashboard_admin')]
Cette annotation définit la route accessible via /dashboardAdmin et la nomme app_dashboard_admin, ce qui permet d’y faire référence facilement dans le code (par ex. avec path('app_dashboard_admin')).

3. Signature de la méthode

public function dashboardAdmin(EntityManagerInterface $em): Response
EntityManagerInterface $em : permet d'interagir avec la base de données via Doctrine.
La méthode retourne un objet Response, en l'occurrence un rendu Twig.
4. Récupération de l'utilisateur connecté

$user = $this->getUser();
Méthode standard de Symfony pour obtenir l'utilisateur actuellement connecté.

5. Critère 1 : Notes avec état = "En cours"

$notesEnCours = $em->createQueryBuilder()
    ->select('n')
    ->from(Note::class, 'n')
    ->join('n.etat', 'e')
    ->where('e.nom = :etat')
    ->setParameter('etat', 'En cours')
    ->getQuery()
    ->getResult();
Ce bloc utilise le QueryBuilder de Doctrine pour récupérer toutes les entités Note dont l’état associé (relation n.etat) a pour nom "En cours".

6. Critère 2 : Notes taguées "Urgent"

$notesUrgentes = $em->createQueryBuilder()
    ->select('n')
    ->from(Note::class, 'n')
    ->join('n.tag', 't')
    ->where('t.nom = :tag')
    ->setParameter('tag', 'Urgent')
    ->getQuery()
    ->getResult();
Même principe que précédemment, mais cette fois avec la relation n.tag, pour ne récupérer que les notes ayant le tag "Urgent".

7. Critère 3 : Notes de l'utilisateur connecté

$notes = $user->getNotes();
On suppose ici que l'entité User a une relation (par exemple OneToMany) vers Note, via une méthode getNotes(). Cela retourne une Collection de notes associées à cet utilisateur.

8. Critère 4 : Filtrage "en cours" côté collection

$etatEnCours = $em->getRepository(Etat::class)->findOneBy(['nom' => 'En cours']);
$criteriaEtat = Criteria::create()->where(Criteria::expr()->eq('etat', $etatEnCours));
$notesEnCours2 = $notes->matching($criteriaEtat);
Ici, on applique un filtre en mémoire (via Doctrine Collections) sur la collection de notes de l’utilisateur, pour ne garder que celles avec un état "En cours". Cela évite une requête SQL, mais ne fonctionne que sur des entités déjà chargées.

9. Rendu de la vue

return $this->render('dashboard/admin.html.twig', [
    'notes_en_cours' => $notesEnCours,
    'notes_en_cours2' => $notesEnCours2,
    'notes_urgentes' => $notesUrgentes,
    'notes_utilisateur' => $notes,
]);
On transmet à Twig :

Les notes "En cours" via requête DQL.
Les notes "En cours" de l’utilisateur (filtrées en mémoire).
Les notes urgentes.
Toutes les notes de l’utilisateur.