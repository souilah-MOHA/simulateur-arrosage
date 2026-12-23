# Simulateur d'arrosage

Capteur d'humidité ou minuterie : lequel utilise moins d'eau ? **[Ouvrir le simulateur](https://souilah-moha.github.io/simulateur-arrosage/)**

*Compare sensor-based and timer-based irrigation, then copy the matching Arduino code.*

- Règle les deux seuils, la température, la pluie et la minuterie.
- Compare les courbes et les litres sur 7 jours.
- Copie le code Arduino avec tes réglages. Il arrête la pompe après 60 s si l'humidité ne monte pas.

## Le modèle

Le sol sèche plus vite quand il fait chaud, en milieu de journée et quand il est humide. La pompe ajoute 1 L/min à 10 L de sol. L'arrosage par capteur utilise deux seuils (hystérésis) pour éviter que la pompe démarre et s'arrête sans cesse.

C'est un modèle simplifié pour comparer deux méthodes. Les valeurs ne sont pas des mesures. Le code Arduino est à tester avec ton propre capteur.

Licence MIT.

## Auteur

Mohammed Souilah, étudiant en CPGE TSI à Oujda (Maroc). Projet réalisé avec l'aide de Claude (IA).
