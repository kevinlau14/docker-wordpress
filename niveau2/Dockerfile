# Image de base : WordPress officiel
FROM wordpress:latest

LABEL description="WordPress personnalise - TP Docker niveau 2"

# Health check : verifie toutes les 30 s que le serveur web repond
HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
  CMD curl -fs -o /dev/null http://localhost/ || exit 1
