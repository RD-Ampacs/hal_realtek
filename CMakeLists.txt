# Copyright (c) 2024 Realtek Semiconductor Corp.
# SPDX-License-Identifier: Apache-2.0

add_subdirectory_ifdef(CONFIG_SOC_FAMILY_REALTEK_AMEBA ameba)
if(CONFIG_SOC_SERIES_RTL87X3G)
  add_subdirectory(rtl87x3g)
elseif(CONFIG_SOC_FAMILY_REALTEK_BEE)
  add_subdirectory(bee)
endif()
