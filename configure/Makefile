TOP=..

include $(TOP)/configure/CONFIG

ifeq ($(STATIC_BUILD),YES)
$(error Use of static build is not an option for pyDevSup)
endif

ifeq ($(T_A),windows-x64-static)
$(error Use of static build is not an option for pyDevSup)
endif

PYTHON ?= python$(PY_VER)

TARGETS = $(CONFIG_TARGETS)

ifdef T_A
CFG = CONFIG_PY RULES_PY os/CONFIG_PY.Common.$(T_A)
endif

CONFIGS = $(subst ../,,$(wildcard $(CONFIG_INSTALLS)))

include $(TOP)/configure/RULES

os/CONFIG_PY.Common.$(T_A): $(TOP)/makehelper.py
	$(PYTHON) $< $@

ifdef BASE_3_15
realclean: py_clean
else
realclean:: py_clean
endif

py_clean:
	$(RMDIR) os
