After the Nanjing Meeting we decided to couple SUEWS with WRF model directly, rather than to use other LSM as a carrier. The coupling work has been done based on WRFv3.9.1.1 and simplified SUEWS, although it is not faultless at the moment. It is implemented by optimizing the existing SUEWS model and adding an interface between the two. Here are major modifications from WRF model itself, and [Ting](https://github.com/sunt05) might give us a detailed introduction of SUEWS afterwards. Since the newly released WRFv4.0 has the same framework as before, it is supposed to be easy to apply these changes to the latest WRF.
# WRF Software
All the SUEWS codes are stored in SUEWS subdirectory which is placed under the **WRFV3/phys**. In order to compile SUEWS as a native part of WRF, the following files are modified or added:
* arch/postamble_new

SUEWS subdirectory is included in INCLUDE_MODULES in this file then all the SUEWS generated .mod files can be utilized by other Fortran programs.

```
INCLUDE_MODULES =     $(MODULE_SRCH_FLAG) \
                      $(ESMF_MOD_INC) $(ESMF_LIB_FLAGS) \
                      -I$(WRF_SRC_ROOT_DIR)/main \
                      -I$(WRF_SRC_ROOT_DIR)/external/io_netcdf \
                      -I$(WRF_SRC_ROOT_DIR)/external/io_int \
                      -I$(WRF_SRC_ROOT_DIR)/frame \
                      -I$(WRF_SRC_ROOT_DIR)/share \
                      -I$(WRF_SRC_ROOT_DIR)/phys \
                      -I$(WRF_SRC_ROOT_DIR)/phys/SUEWS \
                      -I$(WRF_SRC_ROOT_DIR)/chem -I$(WRF_SRC_ROOT_DIR)/inc \
                      -I$(NETCDFPATH)/include \
                      CONFIGURE_RTTOV_INC
```

* phys/Makefile

Makefile in WRFV3/phys directory is modified so make can be call recursively under the SUEWS subdirectory.

```
$(LIBTARGET) :
		if [ $(WRF_NMM_CORE) -eq 1 ] ; then \
                  $(MAKE) $(J) nmm_contrib  ; \
                  $(AR) $(ARFLAGS) ../main/$(LIBWRFLIB) $(MODULES) $(OBJS) \
                                   $(NMM_OBJS) $(NMM_MODULES) \
                                   $(DIAGNOSTIC_MODULES_NMM) ; \
                else \
		$(MAKE) suews_model    ; \
		$(MAKE) $(J) non_nmm      ; \
		$(AR) $(ARFLAGS) ../main/$(LIBWRFLIB) \
		$(SUEWS_MODULES) \
		$(MODULES) $(OBJS) \
		$(FIRE_MODULES) \
		$(DIAGNOSTIC_MODULES_EM)  ; \
                fi

include ../configure.wrf

nmm_contrib : $(NMM_OBJS) $(NMM_MODULES) $(MODULES) $(OBJS) $(DIAGNOSTIC_MODULES_NMM)

non_nmm : $(MODULES) $(FIRE_MODULES) $(WIND_MODULES) $(OBJS) $(DIAGNOSTIC_MODULES_EM)

suews_model:
	$(MAKE) -C $(SUEWS_dir) sumin # make SuMin with the `sumin` recipe
```

* main/depend.common

The interface subprogram is called module_sf_suews.F and its corresponding object file depends on the SUEWS objects excepts for the main program of SUEWS. The dependencies are added as:

```
SUEWS_dir = ./SUEWS
SUEWS_FILES_f95 = $(wildcard $(SUEWS_dir)/suews*.f95)
SUEWS_FILES = $(filter-out $(SUEWS_dir)/suews_program.f95, $(SUEWS_FILES_f95))
SUEWS_MODULES = $(patsubst %.f95,%.o,$(SUEWS_FILES))
module_sf_suews.o: $(SUEWS_MODULES)
```

* Registry.EM_COMMON

Now SUEWS serves as the ninth land surface scheme which can be easily selected in namelist.input when running WRF (sf_surface_physics = 9). 

```
package   suewsscheme    sf_surface_physics==9       -             state:LAI_SUEWS,albDecTr_SUEWS,albEveTr_SUEWS,albGrass_SUEWS,DecidCap_SUEWS,porosity_SUEWS,GDD_SUEWS,HDD_SUEWS,state_SUEWS,soilmoist_SUEWS,surf_var_SUEWS,landusef_SUEWS,alb_SUEWS,emis_SUEWS,qn1_av_SUEWS,qn1_s_SUEWS,dqndt_SUEWS,dqnsdt_SUEWS,MeltWaterStore,SnowAlb,WUDay,z0m_in,zdm_in          
```

Meanwhile, a variable to record the timestep of previous time step used by SUEWS is defined:
```
rconfig   real    dt_prev                 derived              max_domains    2.      h     "dt_prev"   "TEMPORAL RESOLUTION"      "SECONDS"
```