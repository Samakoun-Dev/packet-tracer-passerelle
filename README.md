# Diagnostic d'une panne de passerelle avec Cisco Packet Tracer

Projet personnel réalisé seul, en simulation, avec **Cisco Packet Tracer** (décembre 2026). Il fait suite au projet [packet-tracer-panne](https://github.com/Samakoun-Dev/packet-tracer-panne).

Deux réseaux sont reliés par un routeur Cisco. Un poste reçoit une **passerelle par défaut erronée** : il joint toujours son voisin et même le routeur, mais plus l'autre réseau. Ce projet montre comment trouver la cause sans tomber dans le piège du ping qui réussit.

📄 **[Rapport complet (PDF)](docs/rapport-packet-tracer-passerelle.pdf)** · 🌐 **[Étude de cas sur mon portfolio](https://samakoun-dev.github.io/projets/packet-tracer-passerelle/)**

## Architecture

![Topologie : un routeur Cisco 2911 relie deux réseaux, chacun avec un switch 2960 et deux PC](docs/topologie.svg)

| Équipement | Interface | Adresse IPv4 | Masque | Passerelle |
| --- | --- | --- | --- | --- |
| Routeur 2911 | Gig0/0 (LAN A) | 192.168.10.254 | 255.255.255.0 | sans objet |
| Routeur 2911 | Gig0/1 (LAN B) | 192.168.20.254 | 255.255.255.0 | sans objet |
| PC0 | Switch0 Fa0/1 | 192.168.10.1 | 255.255.255.0 | 192.168.10.254 |
| PC1 | Switch0 Fa0/2 | 192.168.10.2 | 255.255.255.0 | 192.168.10.254 |
| PC2 | Switch1 Fa0/1 | 192.168.20.1 | 255.255.255.0 | 192.168.20.254 |
| PC3 | Switch1 Fa0/2 | 192.168.20.2 | 255.255.255.0 | 192.168.20.254 |

Matériel simulé : 1 routeur Cisco 2911, 2 switchs Cisco 2960-24TT, 4 PC, câbles cuivre droits. Chaque switch est relié au routeur par son port Gig0/1.

## Configuration du routeur

```
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.10.254 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 192.168.20.254 255.255.255.0
 no shutdown
end
write memory
show ip interface brief
```

## Démarche

1. **Réseau de référence** : PC0 joint PC1, sa passerelle et PC3. Le TTL reçu de PC3 vaut 127 au lieu de 128 : le paquet a bien traversé le routeur.
2. **Panne provoquée** : la passerelle de PC3 passe de `192.168.20.254` à `192.168.20.250`, une adresse qu'aucun appareil n'utilise.
3. **Symptômes** :

   | Test | Résultat |
   | --- | --- |
   | PC3 → PC2 (même réseau) | ✅ 0 % de perte |
   | PC3 → routeur 192.168.20.254 | ✅ 0 % de perte |
   | PC3 → PC0 (autre réseau) | ❌ 100 % de perte |
   | PC0 → PC3 | ❌ 100 % de perte |

4. **Diagnostic par élimination** : la liaison fonctionne (PC3 joint PC2), le routeur fonctionne (il répond, et les autres postes communiquent entre réseaux). Reste la configuration IP du poste : `ipconfig` montre `Default Gateway = 192.168.20.250`.
5. **Solution** : la passerelle revient à `192.168.20.254`. Les pings repassent à 0 % de perte dans les deux sens.

## Le piège du ping qui réussit

![Où PC3 envoie un paquet pendant la panne](docs/decision.svg)

Quand PC3 ping `192.168.20.254`, cette adresse est dans son propre réseau : il lui parle directement, sans utiliser son réglage de passerelle. Le ping réussit donc même si la passerelle configurée est fausse. Ce réglage ne sert que pour joindre un autre réseau, et c'est seulement là que la panne apparaît.

Dans le sens PC0 → PC3, la requête arrive jusqu'à PC3, mais sa réponse part vers `192.168.20.250` et se perd. La passerelle erronée d'un seul poste coupe donc la communication dans les deux sens.

## Captures

| Étape | Capture |
| --- | --- |
| Interfaces du routeur configurées | [01-routeur-interfaces.png](01-routeur-interfaces.png) |
| Réseau de référence : pings réussis | [02-pings-ok.png](02-pings-ok.png) |
| Panne vue depuis PC0 | [03-panne-pc0-vers-pc3.png](03-panne-pc0-vers-pc3.png) |
| Panne vue depuis PC3 | [04-panne-pings-pc3.png](04-panne-pings-pc3.png) |
| `ipconfig` sur PC3 pendant la panne | [05-ipconfig-pc3.png](05-ipconfig-pc3.png) |
| Après correction, depuis PC3 | [06-solution-pc3.png](06-solution-pc3.png) |
| Après correction, depuis PC0 | [07-solution-pc0.png](07-solution-pc0.png) |

## Fichiers

- `reseau-panne-passerelle.pkt` : le réseau, à ouvrir avec Cisco Packet Tracer
- `docs/rapport-packet-tracer-passerelle.pdf` : le rapport détaillé
- `docs/topologie.svg`, `docs/decision.svg` : les schémas

## Compétences mobilisées

Configuration de base d'un routeur Cisco en CLI · rôle de la passerelle par défaut · trafic local et trafic routé · lecture du TTL · diagnostic par élimination · documentation d'un incident (symptômes, cause, solution, vérification).

## Pour aller plus loin

- Distribuer les adresses et la passerelle par DHCP pour éviter les erreurs de saisie.
- Suivre en mode Simulation la réponse de PC3 qui se perd.
- Ajouter un second routeur et configurer une route statique.

---

Samakoun Kamissoko · [Portfolio](https://samakoun-dev.github.io) · [LinkedIn](https://www.linkedin.com/in/samakoun-kamissoko)
