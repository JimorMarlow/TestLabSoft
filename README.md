#### TestLabSoft
Отладочный проект для разработки алгоритмов для Arduino и UnitTest в среде Platformio + VSCode
https://docs.platformio.org/en/latest/advanced/unit-testing/index.html
Не преполагается использование какого-либо оборудования, только абстрактное тестирование общего для всех платформ кода

На данный момент никак не соображу, как правильно собрать и запустить тесты под Win11. gcc последний установлен. Как добиться читаемого текста в output terminal тоже пока не ясно.

Processing test_desktop in native environment
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
Building...
"gcc" \xad\xa5 \xef\xa5\xe2\xe1\xef \xa2\xad\xe3\xe2७\xad\xa5\xa9 \xa8\xab\xa8 \xa2\xad\xa5譥\xa9
\xaa\xae\xac\xa0\xad\xa4\xae\xa9, \xa8ᯮ\xab\xad塞\xae\xa9 \xafணࠬ\xac\xae\xa9 \xa8\xab\xa8 \xaf\xa0\xaa\xa5\xe2\xad\xeb\xac 䠩\xab\xae\xac.
"g++" \xad\xa5 \xef\xa5\xe2\xe1\xef \xa2\xad\xe3\xe2७\xad\xa5\xa9 \xa8\xab\xa8 \xa2\xad\xa5譥\xa9
\xaa\xae\xac\xa0\xad\xa4\xae\xa9, \xa8ᯮ\xab\xad塞\xae\xa9 \xafணࠬ\xac\xae\xa9 \xa8\xab\xa8 \xaf\xa0\xaa\xa5\xe2\xad\xeb\xac 䠩\xab\xae\xac.
*** [.pio\build\native\unity_config_build\unity_config.o] Error 1
*** [.pio\build\native\test\test_desktop\test_native_main.o] Error 1
"g++" \xad\xa5 \xef\xa5\xe2\xe1\xef \xa2\xad\xe3\xe2७\xad\xa5\xa9 \xa8\xab\xa8 \xa2\xad\xa5譥\xa9
\xaa\xae\xac\xa0\xad\xa4\xae\xa9, \xa8ᯮ\xab\xad塞\xae\xa9 \xafணࠬ\xac\xae\xa9 \xa8\xab\xa8 \xaf\xa0\xaa\xa5\xe2\xad\xeb\xac 䠩\xab\xae\xac.
*** [.pio\build\native\lib558\Add\add.o] Error 1
Building stage has failed, see errors above. Use `pio test -vvv` option to enable verbose output.
----------------------------------------------------------- native:test_desktop [ERRORED] Took 0.85 seconds -----------------------------------------------------------

=============================================================================== SUMMARY ===============================================================================
Environment    Test          Status    Duration
-------------  ------------  --------  ------------
native         test_desktop  ERRORED   00:00:00.847
