✅ 1. Requête simple : Toutes les VieNote d'une Note donnée

$vieNotes = $entityManager->getRepository(VieNote::class)
    ->createQueryBuilder('v')
    ->where('v.note = :note')
    ->setParameter('note', $note)
    ->orderBy('v.modifiedAt', 'DESC')
    ->getQuery()
    ->getResult();

🔍 Utilité : Afficher l’historique d’une note spécifique, classé du plus récent au plus ancien.
✅ 2. Avec Criteria : récupérer les 5 dernières modifications d’un utilisateur

use Doctrine\Common\Collections\Criteria;

$criteria = Criteria::create()
    ->where(Criteria::expr()->eq('modifiedBy', $user))
    ->orderBy(['modifiedAt' => 'DESC'])
    ->setMaxResults(5);

$vieNoteRepo = $entityManager->getRepository(VieNote::class);
$results = $vieNoteRepo->matching($criteria);

🧠 Note : matching() ne fonctionne que si tu passes par une collection Doctrine (ex : $user->getVieNotes()->matching(...)).
Pour une requête en base complète, privilégie le QueryBuilder.
✅ 3. Requête avec JOIN : Toutes les VieNote modifiées par un utilisateur, avec info sur la Note

`$vieNotes = $entityManager->getRepository(VieNote::class)`
    `->createQueryBuilder('v')`
    `->join('v.note', 'n')`
    `->addSelect('n')`
    `->where('v.modifiedBy = :user')`
    `->setParameter('user', $user)`
    `->orderBy('v.modifiedAt', 'DESC')`
    `->getQuery()`
    `->getResult();`

🔍 Cela récupère toutes les VieNote d’un utilisateur avec la Note associée, pour éviter les requêtes supplémentaires (addSelect('n')).