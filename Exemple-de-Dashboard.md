<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Dashboard - Notes & Tâches</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body {
      min-height: 100vh;
      display: flex;
      overflow-x: hidden;
    }
    .sidebar {
      width: 250px;
      background-color: #343a40;
      min-height: 100vh;
      color: white;
    }
    .sidebar a {
      color: white;
      text-decoration: none;
      padding: 10px 20px;
      display: block;
    }
    .sidebar a:hover {
      background-color: #495057;
    }
    .content {
      flex: 1;
      padding: 20px;
      background-color: #f8f9fa;
    }
    .topbar {
      padding: 10px 20px;
      background-color: white;
      border-bottom: 1px solid #dee2e6;
    }
  </style>
</head>
<body>

  <!-- Sidebar -->
  <div class="sidebar d-flex flex-column p-3">
    <h4 class="text-center mb-4">Mon App</h4>
    <a href="#">📋 Tableau de bord</a>
    <a href="#">📝 Mes notes</a>
    <a href="#">✅ Mes tâches</a>
    <a href="#">⚙️ Paramètres</a>
    <a href="#">🚪 Déconnexion</a>
  </div>

  <!-- Contenu principal -->
  <div class="content">
    <!-- Topbar -->
    <div class="topbar d-flex justify-content-between align-items-center">
      <h5 class="mb-0">Bienvenue, Camyla</h5>
      <span class="text-muted">📅 16 mai 2025</span>
    </div>

    <!-- Tableau des tâches -->
    <div class="mt-4">
      <h6>Tâches à faire</h6>
      <table class="table table-hover bg-white shadow-sm">
        <thead class="table-light">
          <tr>
            <th scope="col">Tâche</th>
            <th scope="col">Date limite</th>
            <th scope="col">Statut</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Préparer la réunion de lundi</td>
            <td>20/05/2025</td>
            <td><span class="badge bg-warning text-dark">En cours</span></td>
          </tr>
          <tr>
            <td>Envoyer le rapport trimestriel</td>
            <td>22/05/2025</td>
            <td><span class="badge bg-success">Terminé</span></td>
          </tr>
          <tr>
            <td>Organiser la formation</td>
            <td>25/05/2025</td>
            <td><span class="badge bg-danger">En retard</span></td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Bloc des notes -->
    <div class="mt-5">
      <h6>Mes notes</h6>
      <div class="row g-3">
        <div class="col-md-4">
          <div class="card shadow-sm">
            <div class="card-body">
              <h6 class="card-title">Note rapide</h6>
              <p class="card-text">Appeler le client X avant vendredi.</p>
            </div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card shadow-sm">
            <div class="card-body">
              <h6 class="card-title">À intégrer dans le rapport</h6>
              <p class="card-text">Mentionner les KPIs du mois de mai.</p>
            </div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card shadow-sm">
            <div class="card-body">
              <h6 class="card-title">Rappel</h6>
              <p class="card-text">Préparer le tableau comparatif pour lundi.</p>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
