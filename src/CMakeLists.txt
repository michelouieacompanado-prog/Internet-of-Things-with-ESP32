set(COMMON_SRCS
    "common/app_blecommon.c"
    "common/app_ledattn.c"
)

if(DEFINED ENV{PIOENV} AND "$ENV{PIOENV}" STREQUAL "gateway")
    set(NODE_SRCS
        "gateway/main.c"
        "gateway/app_ble.c"
        "gateway/app_ip.c"
        "gateway/app_web.c"
    )
    set(NODE_INC "../include/gateway")
elseif(DEFINED ENV{PIOENV} AND "$ENV{PIOENV}" STREQUAL "switch")
    set(NODE_SRCS
        "switch/main.c"
        "switch/app_ble.c"
        "switch/app_sw.c"
    )
    set(NODE_INC "../include/switch")
else()
    set(NODE_SRCS
        "light_sensor/main.c"
        "light_sensor/app_ble.c"
        "light_sensor/app_sensor.c"
    )
    set(NODE_INC "../include/light_sensor")
endif()

idf_component_register(
    SRCS ${COMMON_SRCS} ${NODE_SRCS}
    INCLUDE_DIRS "../include/common" "${NODE_INC}"
)
