cat > /var/www/moodle/README.md <<'EOF'
# Moodle 4.5 – instalacja rekrutacyjna

Projekt przedstawia uruchomienie Moodle 4.5 na Debianie 13.

## Stack
- Debian 13
- Apache2
- PHP 8.3
- PostgreSQL
- Moodle 4.5

## Wykonane prace
- konfiguracja SSH dla roota z kluczem
- przygotowanie serwera bez GUI
- instalacja Apache, PHP i PostgreSQL
- konfiguracja bazy danych
- instalacja Moodle 4.5
- konfiguracja VirtualHost Apache
- konfiguracja cron Moodle

## Ważne
Repozytorium nie zawiera:
- config.php
- katalogu moodledata
- haseł
- danych bazy
EOF