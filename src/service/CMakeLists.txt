add_library(clock-service STATIC alarmservice.cpp)
target_link_libraries(clock-service PUBLIC clock-alarm-logic)

add_executable(orbital-clock-alarms main.cpp)
target_link_libraries(orbital-clock-alarms PRIVATE clock-service)
install(TARGETS orbital-clock-alarms RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

# The translated copy, which the top level's dot_add_translations makes.
install(FILES ${CMAKE_BINARY_DIR}/orbital-clock-alarms.desktop DESTINATION ${CMAKE_INSTALL_FULL_SYSCONFDIR}/xdg/autostart)
configure_file(org.orbital.ClockAlarms.service.in ${CMAKE_CURRENT_BINARY_DIR}/org.orbital.ClockAlarms.service @ONLY)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/org.orbital.ClockAlarms.service
        DESTINATION ${CMAKE_INSTALL_DATADIR}/dbus-1/services)
