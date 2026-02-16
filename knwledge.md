## day 1

1. Why is network considered unreliable even inside a datacenter?

Parce que c'est un systéme dont le fonctionnement dépend du fournisseur. On n'a pas le contrôle sur cet élément là.
C'est la réson pour laquelle, il faut plusieurs fournisseurs d'internet dans un datacenter au cas ou un tombe en panne oubien, une perte de packet, un autre prend le relai.

2. If a node doesn’t respond, how do you know if:

- It crashed?

- It’s slow?

- The network dropped the packet?

Si un noeud ne répond pas, Pour savoir si il a crash, il faut utiliser un health check. Si on a une réponse 200 OK, c'est à dire que le noeud met du temps à répondre. Pour savoir si le packend est drop, on peux faire un ping sur ce noeud pour savoir s'il y'a du loss.

3. Why is retrying a request dangerous?

