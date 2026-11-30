# Grant Repayment AI

Болжау аналитикасы мен жасанды интеллект алгоритмдері негізінде мемлекеттік білім гранттарын өтеу үдерістерін басқаруға арналған интеллектуалды қосымша.
Жүйе грант алған түлектердің өтеу міндеттемесін бақылайды, төлемді кешіктіру тәуекелін болжайды және мамандарға шешім қабылдауға көмектеседі.

## Мақсаты
Мемлекеттік білім гранттарын өтеу үдерісін автоматтандыру және ЖИ көмегімен міндеттемені орындамау тәуекелін алдын ала анықтау.

## Пайдаланушылар
- Грант алушы (түлек)
- Өтеу жөніндегі маман
- Талдаушы
- Әкімші

## Талаптар
1. Грант алушы жүйеге кіріп, өз грант міндеттемесі туралы ақпаратты қарайды.
2. Грант алушы жұмысқа орналасу немесе өтеу жоспарына өтінім береді.
3. Жүйе өтінімдегі деректердің дұрыстығын тексереді.
4. Жүйе ЖИ моделі арқылы өтеуді кешіктіру тәуекелін болжайды.
5. Маман өтінімді қарап, бекітеді немесе қабылдамайды.
6. Жүйе грант алушыға өтінім күйі туралы хабарлама жібереді.
7. Талдаушы болжау нәтижелері мен өтеу статистикасын есеп түрінде қарайды.
8. Әкімші пайдаланушыларды және жүйе баптауларын басқарады.

## Құжаттама
- [Activity: өтеу өтінімін беру](docs/analysis/activity-submit-repayment-request.png)
- [Sequence: өтеу өтінімін беру](docs/analysis/sequence-submit-repayment-request.png)
- [DFD: контекстік диаграмма](docs/analysis/dfd-context.png) ([drawio](docs/analysis/dfd-context.drawio))
- [DFD: 0-деңгейлі диаграмма](docs/analysis/dfd-level0.png) ([drawio](docs/analysis/dfd-level0.drawio))
- [DFD: 1-деңгейлі диаграмма](docs/analysis/dfd-level1.png) ([drawio](docs/analysis/dfd-level1.drawio))
- [ERD: деректер қорының моделі](docs/database/erd.png) ([drawio](docs/database/erd.drawio))
- [SQL: деректер қорының схемасы және сұраныстар](docs/database/schema.sql)
- [SQL: сұраныстар нәтижесі](docs/database/query-results.png)

## Интерфейс

### Навигация және экран макеттері
- [Навигация диаграммасы](docs/ui/navigation.png) ([drawio](docs/ui/navigation.drawio))
- [01. Кіру экраны](docs/ui/screens/01-login.png) ([drawio](docs/ui/screens/01-login.drawio))
- [02. Басты бет (Грант кабинеті)](docs/ui/screens/02-home.png) ([drawio](docs/ui/screens/02-home.drawio))
- [03. Өтеу өтінімін беру формасы (Sequence)](docs/ui/screens/03-request-form.png) ([drawio](docs/ui/screens/03-request-form.drawio))
- [04. Қате хабарламасы (Sequence alt)](docs/ui/screens/04-error-state.png) ([drawio](docs/ui/screens/04-error-state.drawio))
- [05. Өтінімдер тізімі және ЖИ тәуекел бағасы](docs/ui/screens/05-requests-list.png) ([drawio](docs/ui/screens/05-requests-list.drawio))
- [06. Аналитикалық есеп және профиль](docs/ui/screens/06-analytics-profile.png) ([drawio](docs/ui/screens/06-analytics-profile.drawio))
- [Интерфейсті бағалау есебі](docs/ui/evaluation.md)

### Түстер палитрасы және `status` мәндерінің түстер кестесі

| Түс атауы | HEX коды | Қолданылу мақсаты / `schema.sql` `status` мәні |
|-----------|----------|----------------------------------------------|
| Көк (Primary) | `#1E40AF` | Негізгі әрекет батырмалары мен экран тақырыптары |
| Бейтарап сұр-ақ | `#F8FAFC` | Фон, енгізу өрістері және ақпараттық карточкалар |
| Сары (Warning) | `#F59E0B` | `repayment_requests.status = 'pending'` (Қарауда / күтуде) |
| Жасыл (Success) | `#16A34A` | `repayment_requests.status = 'approved'` (Бекітілген өтінім) |
| Қызыл (Danger) | `#DC2626` | `repayment_requests.status = 'rejected'` (Қабылданбаған) және тексеру қателері |

### Экрандар, талаптар және деректер қорының сәйкестік кестесі

| Экран | Талап (README) | Кесте (`schema.sql`) | Бағандар |
|-------|----------------|----------------------|----------|
| `01. Кіру экраны` | Т1 | `users` | `iin`, `email`, `role` |
| `02. Басты бет (Грант кабинеті)` | Т1, Т6 | `grants`, `repayment_requests` | `grant_id`, `university`, `specialty`, `grant_amount`, `required_months`, `status` |
| `03. Өтеу өтінімін беру формасы` | Т2, Т3, Т4 | `repayment_requests`, `graduate_organizations` | `grant_id`, `request_type`, `submitted_at`, `status`, `org_id`, `position`, `start_date` |
| `04. Қате хабарламасы (alt)` | Т3 | `organizations`, `graduate_organizations` | `bin`, `start_date` |
| `05. Өтінімдер тізімі және ЖИ болжамы` | Т4, Т5, Т6 | `users`, `grants`, `repayment_requests`, `risk_predictions` | `full_name`, `specialty`, `request_type`, `status`, `risk_level`, `risk_score` |
| `06. Аналитикалық есеп және профиль` | Т7, Т8 | `repayment_requests`, `users` | `status`, `full_name`, `iin`, `email`, `role` |
