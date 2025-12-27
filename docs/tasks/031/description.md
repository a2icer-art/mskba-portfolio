# task_init_description
Вынести логику формирования навигации и списка площадок из routes/web.php в промежуточный слой VenueCatalogService с методами getNavigationItems и getHallsList.

# task_short_description
Добавить VenueCatalogService для навигации и списка площадок.

# task_full_description
Нужно вынести сбор навигации по типам площадок и построение списка площадок из routes/web.php в доменный сервис Venues. Сервис VenueCatalogService должен предоставлять методы getNavigationItems() и getHallsList(), а маршруты должны стать тонкими и использовать сервис. Логика подстановки plural_name и slug-типов остается прежней.
