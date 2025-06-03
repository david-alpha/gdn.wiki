⚠️ Fichier 1 : insecure.php — exemple vulnérable à l'injection SQL
<?php
// Connexion PDO (vulnérable)
$pdo = new PDO('mysql:host=localhost;dbname=testdb', 'root', '');

// Récupère les données de l'utilisateur via GET
$username = $_GET['username'];

// ⚠️ Requête vulnérable à l'injection SQL
$sql = "SELECT * FROM users WHERE username = '$username'";
$stmt = $pdo->query($sql);

echo "<h2>Résultat :</h2>";
foreach ($stmt as $row) {
    echo "Nom d'utilisateur : " . htmlspecialchars($row['username']) . "<br>";
}
?>
Exploitation possible via URL :

http://localhost/insecure.php?username=' OR '1'='1
Cela retourne tous les utilisateurs (classique injection SQL).

✅ Fichier 2 : secure.php — version protégée avec requête préparée
<?php
// Connexion PDO sécurisée
$pdo = new PDO('mysql:host=localhost;dbname=testdb', 'root', '');

// Requête préparée sécurisée
$username = $_GET['username'] ?? '';

$sql = "SELECT * FROM users WHERE username = :username";
$stmt = $pdo->prepare($sql);
$stmt->execute(['username' => $username]);

echo "<h2>Résultat :</h2>";
foreach ($stmt as $row) {
    echo "Nom d'utilisateur : " . htmlspecialchars($row['username']) . "<br>";
}
?>
Cette version empêche toute injection, car les paramètres sont liés correctement avec prepare et execute.

➕ Recommandations supplémentaires :
Toujours valider et nettoyer les entrées utilisateur.
Utiliser htmlspecialchars() pour éviter les failles XSS à l'affichage.
Ne pas afficher les erreurs SQL en production (PDO::ERRMODE_SILENT ou journalisation).