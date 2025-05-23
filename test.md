-- Insérer un utilisateur
INSERT INTO user (id, email, roles, password, nom, prenom, is_actif) VALUES
(1, 'test@example.com', '["ROLE_USER"]', '$2y$13$EXAMPLEHASHEDPASSWORD', 'Dupont', 'Jean', 1);

-- Insérer les états
INSERT INTO etat (id, nom, couleur) VALUES
(1, 'À faire', '#ff4d4d'),
(2, 'En cours', '#ffd633'),
(3, 'Terminé', '#28a745');

-- Insérer les tags
INSERT INTO tag (id, nom) VALUES
(1, 'Urgent'),
(2, 'Rapide'),
(3, 'Important'),
(4, 'Client'),
(5, 'Interne'),
(6, 'RH'),
(7, 'Projet X'),
(8, 'Annuel'),
(9, 'Reporting'),
(10, 'Communication');

-- Insérer les notes
INSERT INTO note (id, titre, contenu, user_id, etat_id) VALUES
(1, 'Rédiger compte rendu réunion', 'Rédiger compte rendu réunion - détails à compléter...', 1, 1),
(2, 'Préparer voyage d''équipe', 'Préparer voyage d''équipe - détails à compléter...', 1, 2),
(3, 'Mettre à jour la base clients', 'Mettre à jour la base clients - détails à compléter...', 1, 3),
(4, 'Organiser la réunion de lancement', 'Organiser la réunion de lancement - détails à compléter...', 1, 1),
(5, 'Planifier les entretiens annuels', 'Planifier les entretiens annuels - détails à compléter...', 1, 2),
(6, 'Créer un planning de production', 'Créer un planning de production - détails à compléter...', 1, 1),
(7, 'Finaliser le rapport trimestriel', 'Finaliser le rapport trimestriel - détails à compléter...', 1, 3),
(8, 'Répondre aux mails urgents', 'Répondre aux mails urgents - détails à compléter...', 1, 2),
(9, 'Préparer la présentation client', 'Préparer la présentation client - détails à compléter...', 1, 1),
(10, 'Analyser les résultats du sondage', 'Analyser les résultats du sondage - détails à compléter...', 1, 3),
(11, 'Archiver les documents RH', 'Archiver les documents RH - détails à compléter...', 1, 2),
(12, 'Créer un support de formation', 'Créer un support de formation - détails à compléter...', 1, 3),
(13, 'Définir les objectifs du trimestre', 'Définir les objectifs du trimestre - détails à compléter...', 1, 1),
(14, 'Élaborer une stratégie marketing', 'Élaborer une stratégie marketing - détails à compléter...', 1, 3),
(15, 'Réviser les contrats fournisseurs', 'Réviser les contrats fournisseurs - détails à compléter...', 1, 2),
(16, 'Tester les nouvelles fonctionnalités', 'Tester les nouvelles fonctionnalités - détails à compléter...', 1, 1),
(17, 'Planifier une session brainstorming', 'Planifier une session brainstorming - détails à compléter...', 1, 3),
(18, 'Analyser les retours utilisateurs', 'Analyser les retours utilisateurs - détails à compléter...', 1, 2),
(19, 'Vérifier la conformité RGPD', 'Vérifier la conformité RGPD - détails à compléter...', 1, 1),
(20, 'Suivre le budget mensuel', 'Suivre le budget mensuel - détails à compléter...', 1, 2),
(21, 'Préparer la newsletter', 'Préparer la newsletter - détails à compléter...', 1, 3),
(22, 'Valider les factures fournisseurs', 'Valider les factures fournisseurs - détails à compléter...', 1, 2),
(23, 'Réorganiser les espaces de travail', 'Réorganiser les espaces de travail - détails à compléter...', 1, 1),
(24, 'Créer un cahier des charges', 'Créer un cahier des charges - détails à compléter...', 1, 3),
(25, 'Former les nouveaux collaborateurs', 'Former les nouveaux collaborateurs - détails à compléter...', 1, 2);

-- Liaisons note_tag (exemples aléatoires de tags pour quelques notes)
INSERT INTO note_tag (note_id, tag_id) VALUES
(1, 1), (1, 3),
(2, 2), (2, 4),
(3, 1), (3, 5),
(4, 7), (4, 9),
(5, 3), (5, 6),
(6, 4), (6, 5),
(7, 8), (7, 10),
(8, 1), (8, 2),
(9, 6), (9, 10),
(10, 7), (10, 3),
(11, 4), (11, 9),
(12, 2), (12, 8),
(13, 1), (13, 3),
(14, 6), (14, 10),
(15, 5), (15, 9),
(16, 7), (16, 8),
(17, 2), (17, 3),
(18, 4), (18, 10),
(19, 6), (19, 7),
(20, 1), (20, 5),
(21, 3), (21, 4),
(22, 2), (22, 6),
(23, 5), (23, 8),
(24, 7), (24, 9),
(25, 10), (25, 1);


// src/Controller/DashboardController.php
namespace App\Controller;

use App\Entity\Note;
use App\Entity\User;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Security\Http\Attribute\IsGranted;

final class DashboardController extends AbstractController
{
    #[IsGranted('ROLE_USER')]
    #[Route('/dashboard', name: 'app_dashboard')]
    public function index(): Response
    {
        return $this->render('dashboard/index.html.twig', [
            'controller_name' => 'DashboardController',
        ]);
    }

    #[IsGranted('ROLE_USER')]
    #[Route('/dashboardExemple', name: 'app_dashboard_exemple')]
    public function dashboardExemple(): Response
    {
        return $this->render('dashboard/exemple.html.twig', [
            'controller_name' => 'DashboardController',
        ]);
    }

    // Admin : démonstration de 3 critères
    #[IsGranted('ROLE_ADMIN')]
    #[Route('/dashboardAdmin', name: 'app_dashboard_admin')]
    public function dashboardAdmin(EntityManagerInterface $em): Response
    {
        $user = $this->getUser();

        // Critère 1 : Notes "En cours"
        $notesEnCours = $em->createQueryBuilder()
            ->select('n')
            ->from(Note::class, 'n')
            ->join('n.etat', 'e')
            ->where('e.nom = :etat')
            ->setParameter('etat', 'En cours')
            ->getQuery()
            ->getResult();

        // Critère 2 : Notes taguées "Urgent"
        $notesUrgentes = $em->createQueryBuilder()
            ->select('n')
            ->from(Note::class, 'n')
            ->join('n.tag', 't')
            ->where('t.nom = :tag')
            ->setParameter('tag', 'Urgent')
            ->getQuery()
            ->getResult();

        // Critère 3 : Notes de l'utilisateur connecté
        $notesUtilisateur = $em->getRepository(Note::class)->findBy(['user' => $user]);

        return $this->render('dashboard/admin.html.twig', [
            'notes_en_cours' => $notesEnCours,
            'notes_urgentes' => $notesUrgentes,
            'notes_utilisateur' => $notesUtilisateur,
        ]);
    }
}
<div class="container mt-4">
    <h1 class="mb-4">Admin – Vue des notes filtrées</h1>

    <div class="row">
        <div class="col-md-4">
            <h5 class="text-primary">📌 Notes "En cours"</h5>
            <ul class="list-group mb-4">
                {% for note in notes_en_cours %}
                    <li class="list-group-item d-flex justify-content-between align-items-center">
                        {{ note.titre }}
                        <span class="badge bg-warning text-dark">{{ note.etat.nom }}</span>
                    </li>
                {% else %}
                    <li class="list-group-item">Aucune note en cours</li>
                {% endfor %}
            </ul>
        </div>

        <div class="col-md-4">
            <h5 class="text-danger">⚡ Notes urgentes</h5>
            <ul class="list-group mb-4">
                {% for note in notes_urgentes %}
                    <li class="list-group-item">
                        {{ note.titre }}<br>
                        <small class="text-muted">{{ note.etat.nom }}</small>
                    </li>
                {% else %}
                    <li class="list-group-item">Aucune note urgente</li>
                {% endfor %}
            </ul>
        </div>

        <div class="col-md-4">
            <h5 class="text-success">👤 Vos notes</h5>
            <ul class="list-group mb-4">
                {% for note in notes_utilisateur %}
                    <li class="list-group-item">
                        {{ note.titre }}<br>
                        <small class="text-muted">{{ note.etat.nom }}</small>
                    </li>
                {% else %}
                    <li class="list-group-item">Aucune note liée à vous</li>
                {% endfor %}
            </ul>
        </div>
    </div>
</div>