Проект может быть запущен средствами Gradle через вкладку Gradle Tasks, как показано на рисунке. Однако этот метод не рекомендован в связи с невозможностью настройки параметров.

<a href="gradle-run-configurations/images/Run-config1.png">![Запуск через Gradle Tasks](gradle-run-configurations/images/Run-config1.png)</a>

Запуск в _Eclipse_ через _Run Configurations_ позволяет персонализировать запуск.
Для этого в меню кнопки Run выбрать пункт _Run Configurations_, как показано на рисунке.

<a href="gradle-run-configurations/images/Run-config2.png">![Создание Run Configurations](gradle-run-configurations/images/Run-config2.png)</a>

В левой панели открывшегося окна нажать кнопку _New launch configuration_.

<a href="gradle-run-configurations/images/Run-config3.png">![New launch configuration](gradle-run-configurations/images/Run-config3.png)</a>

В поле _Name_ ввести имя; к примеру, _z8-template-webserver_.

На вкладке _Main_ ввести в поле _Project_ имя _z8-template_ (или указать его через кнопку _Browse_).
В поле _Main class_ ввести значение _org.zenframework.z8.server.engine.ServerMain_.

<a href="gradle-run-configurations/images/Run-config4.png">![Вкладка Main](gradle-run-configurations/images/Run-config4.png)</a>

Во вкладке _Arguments_ в поле _Program arguments_ указать значение _-server webserver_
В поле _VM Arguments_ значения:
_-Dorg.eclipse.jetty.server.Request.maxFormContentSize=1000000_
_-Dorg.mortbay.http.HttpRequest.maxFormContentSize=1000000_
_-Dz8.webserver.port=9080_

Опцию _Working directory_ установить _Other_ и прописать путь _${workspace_loc:z8-template/target/web/WEB-INF}_

<a href="gradle-run-configurations/images/Run-config5.png">![Вкладка Arguments](gradle-run-configurations/images/Run-config5.png)</a>

Путь можно также указать через кнопку _Worspace_.

<a href="gradle-run-configurations/images/Run-config6.png">![Задать WEB-INF через Worspace](gradle-run-configurations/images/Run-config6.png)</a>