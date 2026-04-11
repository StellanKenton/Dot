idf_component_register(SRCS "main.c" "bsp_wifi.c"
                    PRIV_REQUIRES esp_wifi nvs_flash bt
                    INCLUDE_DIRS ".")
