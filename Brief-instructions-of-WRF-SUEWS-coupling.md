After the Nanjing Meeting we decided to couple SUEWS with WRF model directly, rather than to use other LSM as a carrier. The coupling work has been done based on WRFv3.9.1.1 and simplified SUEWS (SuMin), although it is not faultless at the moment. It is implemented by optimizing the existing SUEWS model and adding an interface between the two. Here are major modifications from WRF model itself, and [Ting](https://github.com/sunt05) might give us a detailed introduction of SUEWS afterwards. Since the newly released WRFv4.0 has the same framework as before, it is supposed to be easy to apply these changes to the latest WRF.

# WRF Software
All the SUEWS codes are stored in SUEWS subdirectory which is placed under the **WRFV3/phys**. In order to compile SUEWS as a native part of WRF, the following files are modified or added:

## arch/postamble_new (TS: deprecated? need to check. might not be necessary)
SUEWS subdirectory is included in INCLUDE_MODULES in this file then all the SUEWS generated _.mod_ files can be utilized by other Fortran programs.
``` make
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

## phys/Makefile (TS: deprecated? need to check. might not be necessary)
Makefile in WRFV3/phys directory is modified so make can be call recursively under the SUEWS subdirectory.
``` make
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

## main/depend.common (TS: deprecated? need to check. might not be necessary)
The interface module is called _module_sf_suews.F_ and its corresponding object file depends on the SUEWS objects excepts for the main program of SUEWS. The dependencies are added as:
``` make
SUEWS_dir = ./SUEWS
SUEWS_FILES_f95 = $(wildcard $(SUEWS_dir)/suews*.f95)
SUEWS_FILES = $(filter-out $(SUEWS_dir)/suews_program.f95, $(SUEWS_FILES_f95))
SUEWS_MODULES = $(patsubst %.f95,%.o,$(SUEWS_FILES))
module_sf_suews.o: $(SUEWS_MODULES)
```

## Registry/Registry.EM_COMMON
Now SUEWS serves as the 9th land surface scheme which can be easily selected in namelist.input when running WRF (sf_surface_physics = 9).
```
package   suewsscheme    sf_surface_physics==9       -             state:LAI_SUEWS,albDecTr_SUEWS,albEveTr_SUEWS,albGrass_SUEWS,DecidCap_SUEWS,porosity_SUEWS,GDD_SUEWS,HDD_SUEWS,state_SUEWS,soilmoist_SUEWS,surf_var_SUEWS,landusef_SUEWS,alb_SUEWS,emis_SUEWS,qn1_av_SUEWS,qn1_s_SUEWS,dqndt_SUEWS,dqnsdt_SUEWS,MeltWaterStore,SnowAlb,WUDay,z0m_in,zdm_in
```

Meanwhile, a variable to record the timestep of previous time step used by SUEWS is defined:
```
rconfig   real    dt_prev                 derived              max_domains    2.      h     "dt_prev"   "TEMPORAL RESOLUTION"      "SECONDS"
```

## Registry/registry.suews
This file is created by this project. It consists of dimensions and variables which should be transferred to SUEWS:

```
#<Table>  <Dim>  <Order> <How defined>         <Coord-axis>  <Dimname in Datasets>
dimspec   nsurf    2     constant=7                  z        num_surf
dimspec   nvegsurf 2     constant=3                  z        num_vegsurf
dimspec   dimgdd   2     constant=5                  z        third_dim_gdd
dimspec   dimhdd   2     constant=12                 z        third_dim_hdd
dimspec   dimwd    2     constant=9                  z        dim_wd

#<Table>   <Type>   <Sym>             <Dims>                <Use>   <NumTLev>   <Stagger>   <IO>   <DNAME>             <DESCRIP>           <UNITS>
state      real     LAI_SUEWS         i{nvegsurf}j          misc    1           -           irh    "LAI_SUEWS"         "LAI_SUEWS"         "m2 m-2"
state      real     albDecTr_SUEWS    ij                    misc    1           -           irh    "albDecTr_SUEWS"    "albDecTr_SUEWS"    ""
state      real     albEveTr_SUEWS    ij                    misc    1           -           irh    "albEveTr_SUEWS"    "albEveTr_SUEWS"    ""
state      real     albGrass_SUEWS    ij                    misc    1           -           irh    "albGrass_SUEWS"    "albGrass_SUEWS"    ""
state      real     DecidCap_SUEWS    ij                    misc    1           -           irh    "DecidCap_SUEWS"    "DecidCap_SUEWS"    "mm"
state      real     porosity_SUEWS    ij                    misc    1           -           irh    "porosity_SUEWS"    "porosity_SUEWS"    ""
state      real     GDD_SUEWS         i{dimgdd}j            misc    1           -           irh    "GDD_SUEWS"         "GDD_SUEWS"         ""
state      real     HDD_SUEWS         i{dimhdd}j            misc    1           -           irh    "HDD_SUEWS"         "HDD_SUEWS"         ""
state      real     state_SUEWS       i{nsurf}j             misc    1           -           irh    "state_SUEWS"       "state_SUEWS"       "mm"
state      real     soilmoist_SUEWS   i{nsurf}j             misc    1           -           irh    "soilmoist_SUEWS"   "soilmoist_SUEWS"   "mm"
state      real     surf_var_SUEWS    i{nsurf}j             misc    1           -           irh    "surf_var_SUEWS"    "surf_var_SUEWS"    "mm"
state      real     landusef_SUEWS    i{nsurf}j             misc    1           -           rh     "landusef_SUEWS"    "landusef_SUEWS"    ""
state      real     alb_SUEWS         i{nsurf}j             misc    1           -           rh     "alb_SUEWS"         "alb_SUEWS"         ""
state      real     emis_SUEWS        i{nsurf}j             misc    1           -           rh     "emis_SUEWS"        "emis_SUEWS"        ""
state      real     qn1_av_SUEWS      ij                    misc    1           -           rh     "qn1_av_SUEWS"      "qn1_av_SUEWS"      "W m-2"
state      real     qn1_s_SUEWS       ij                    misc    1           -           rh     "qn1_s_SUEWS"       "qn1_s_SUEWS"       "W m-2"
state      real     dqndt_SUEWS       ij                    misc    1           -           rh     "dqndt_SUEWS"       "dqndt_SUEWS"       "W m-2 hr-1"
state      real     dqnsdt_SUEWS      ij                    misc    1           -           rh     "dqnsdt_SUEWS"      "dqnsdt_SUEWS"      "W m-2 hr-1"
state      real     MeltWaterStore    i{nsurf}j             misc    1           -           irh    "MeltWaterStore"    "MeltWaterStore"    "mm"
state      real     SnowAlb           ij                    misc    -           -           irh    "SnowAlb"           "SnowAlb"           ""
state      real     WUDay             i{dimwd}j             misc    -           -           irh    "WUDay"             "WUDay"             "mm"
state      real     z0m_in            ij                    misc    1           -           irh    "z0m_in"            "z0m_in"            "m"
state      real     zdm_in            ij                    misc    1           -           irh    "zdm_in"            "zdm_in"            "m"
```

NOTE: a line "include registry.suews" should be added to `Rigistry.EM` rather than `Rigistry` otherwise it will not take effect.

# WRF code
The variables defined in _registry.suews_ are binding to WRF struct-type variable _**grid**_ automatically via Registry so that they can be passed through different modules or subroutines. Four Fortran source code files are involved in the initialization or physics calculation of SUWES. They are:

## share/module_check_a_mundo.F
Lines 2243 and 2244 are added
``` Fortran
      ELSE IF (   model_config_rec % sf_surface_physics(1) .EQ. SUEWSSCHEME   ) THEN
         model_config_rec % num_soil_layers = 5
``` 

## dyn_em/start_em.F
Lines 1268-1274 are added:
``` Fortran
                      ,grid%landusef_SUEWS                                    &
                      ,grid%alb_SUEWS                                         &
                      ,grid%emis_SUEWS                                        &
                      ,grid%qn1_av_SUEWS                                      &
                      ,grid%qn1_s_SUEWS                                       &
                      ,grid%dqndt_SUEWS                                       &
                      ,grid%dqnsdt_SUEWS
```

## phys/module_physics_init.F
Lines 215-221 are added:
``` Fortran
                         ,landusef_SUEWS                       &
                         ,alb_SUEWS                            &
                         ,emis_SUEWS                           &
                         ,qn1_av_SUEWS                         &
                         ,qn1_s_SUEWS                          &
                         ,dqndt_SUEWS                          &
                         ,dqnsdt_SUEWS                         &
```

Lines 405-411 are added:
``` Fortran
  REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: landusef_SUEWS
  REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: alb_SUEWS
  REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: emis_SUEWS
  REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: qn1_av_SUEWS
  REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: qn1_s_SUEWS
  REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: dqndt_SUEWS
  REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: dqnsdt_SUEWS
```

Lines 1140-1149 are added:
``` Fortran
                lu_state,                                       &
                julday,                                         &
                cen_lat,                                        &
                landusef_SUEWS,                                 &
                alb_SUEWS,                                      &
                emis_SUEWS,                                     &
                qn1_av_SUEWS,                                   &
                qn1_s_SUEWS,                                    &
                dqndt_SUEWS,                                    &
                dqnsdt_SUEWS,                                   &
```

Lines 2064-2072 are added:
``` Fortran
                lu_state,                                       &
                julday,                                         &
                cen_lat,                                        &
                landusef_SUEWS,                                 &
                alb_SUEWS,                                      &
                emis_SUEWS,                                     &
                qn1_av_SUEWS,                                   &
                qn1_s_SUEWS,                                    &
                dqndt_SUEWS,dqnsdt_SUEWS,                       &
```

Line 2195 is added:
``` Fortran
   USE module_sf_suews
```

Lines 2313-2321 are added:
``` Fortran
   REAL,OPTIONAL,DIMENSION( : ),INTENT(INOUT)                               :: lu_state
   INTEGER, INTENT(IN)                                                      :: julday
   REAL, INTENT(IN)                                                         :: cen_lat
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: landusef_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: alb_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: emis_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: qn1_av_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: qn1_s_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: dqndt_SUEWS,dqnsdt_SUEWS
```

Lines 2732-2762 are added:
``` Fortran
      CASE (SUEWSSCHEME) ! add for SUEWS by Zhenkun Li, 6/6/2018
           call wrf_debug(100, 'before calling suewsinit')

           CALL suewsinit(                                     &
                         lu_state,                             &
                         MMINLU,                               &
                         julday,                               &
                         cen_lat,                              &
                         NLCAT,                                &
                         landusef,                             &
                         landusef_SUEWS,                       &
                         alb_SUEWS,                            &
                         emis_SUEWS,                           &
                         qn1_av_SUEWS,                         &
                         qn1_s_SUEWS,                          &
                         dqndt_SUEWS,  dqnsdt_SUEWS,           &
                         restart, allowed_to_read,             &
                         ids, ide, jds, jde, kds, kde,         &
                         ims, ime, jms, jme, kms, kme,         &
                         its, ite, jts, jte, kts, kte          )
```

## dyn_em/module_first_rk_step_part1.F

Lines 456 is added
``` Fortran
     &        ,CT=grid%ct , DT=grid%dt, DT_prev=grid%dt_prev ,DX=grid%dx            &
```

Lines 580-603 are added:
``` Fortran
     &        ,year=yr, day_int=day, hour=hr, minute=minute, second=sec             &
     &        ,LAI_SUEWS=grid%LAI_SUEWS                                             &
     &        ,albDecTr_SUEWS=grid%albDecTr_SUEWS                                   &
     &        ,albEveTr_SUEWS=grid%albEveTr_SUEWS                                   &
     &        ,albGrass_SUEWS=grid%albGrass_SUEWS                                   &
     &        ,DecidCap_SUEWS=grid%DecidCap_SUEWS                                   &
     &        ,porosity_SUEWS=grid%porosity_SUEWS                                   &
     &        ,GDD_SUEWS=grid%GDD_SUEWS                                             &
     &        ,HDD_SUEWS=grid%HDD_SUEWS                                             &
     &        ,state_SUEWS=grid%state_SUEWS                                         &
     &        ,soilmoist_SUEWS=grid%soilmoist_SUEWS                                 &
     &        ,surf_var_SUEWS=grid%surf_var_SUEWS                                   &
     &        ,landusef_SUEWS=grid%landusef_SUEWS                                   &
     &        ,alb_SUEWS=grid%alb_SUEWS                                             &
     &        ,emis_SUEWS=grid%emis_SUEWS                                           &
     &        ,qn1_av_SUEWS=grid%qn1_av_SUEWS                                       &
     &        ,qn1_s_SUEWS=grid%qn1_s_SUEWS                                         &
     &        ,dqndt_SUEWS=grid%dqndt_SUEWS                                         &
     &        ,dqnsdt_SUEWS=grid%dqnsdt_SUEWS                                       &
     &        ,MeltWaterStore=grid%MeltWaterStore                                   &
     &        ,SnowAlb=grid%SnowAlb                                                 &
     &        ,WUDay=grid%WUDay                                                     &
     &        ,z0m_in=grid%z0m_in                                                   &
     &        ,zdm_in=grid%zdm_in                                                   &
```

## phys/module_surface_driver.F
Lines 10 is added
``` Fortran
     &          ,chklowq,dt,dt_prev,dx,dz8w,dzs,glw                           &
```

Lines 163-186 are added:
``` Fortran
     &          ,year, day_int, hour, minute, second                  &
     &          ,LAI_SUEWS                                            &
     &          ,albDecTr_SUEWS                                       &
     &          ,albEveTr_SUEWS                                       &
     &          ,albGrass_SUEWS                                       &
     &          ,DecidCap_SUEWS                                       &
     &          ,porosity_SUEWS                                       &
     &          ,GDD_SUEWS                                            &
     &          ,HDD_SUEWS                                            &
     &          ,state_SUEWS                                          &
     &          ,soilmoist_SUEWS                                      &
     &          ,surf_var_SUEWS                                       &
     &          ,landusef_SUEWS                                       &
     &          ,alb_SUEWS                                            &
     &          ,emis_SUEWS                                           &
     &          ,qn1_av_SUEWS                                         &
     &          ,qn1_s_SUEWS                                          &
     &          ,dqndt_SUEWS                                          &
     &          ,dqnsdt_SUEWS                                         &
     &          ,MeltWaterStore                                       &
     &          ,SnowAlb                                              &
     &          ,WUDay                                                &
     &          ,z0m_in                                               &
     &          ,zdm_in                                               &
```

Line 314 and 332 are added:
``` Fortran
                                       ,SUEWSSCHEME               &
```

Line 380 is added:
``` Fortran
   USE module_sf_suews
```
Line 856 is added
``` Fortran
   REAL, INTENT(IN )::   DT_PREV
```

Lines 978-1001 are added:
``` Fortran
   INTEGER, OPTIONAL, INTENT(IN )::   year, day_int, hour, minute, second ! add for SUEWS by Zhenkun Li, 6/6/2018
   REAL,OPTIONAL,DIMENSION(ims:ime,3,jms:jme),INTENT(INOUT)                 :: LAI_SUEWS      !LAI for each veg surface [m2 m-2]
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: albDecTr_SUEWS !Albedo of deciduous trees [-]
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: albEveTr_SUEWS !Albedo of evergreen trees [-]
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: albGrass_SUEWS !Albedo of grass[-]
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: DecidCap_SUEWS !Storage capacity of deciduous trees [mm]
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: porosity_SUEWS !Porosity of deciduous trees [-]
   REAL,OPTIONAL,DIMENSION(ims:ime,5,jms:jme),INTENT(INOUT)                 :: GDD_SUEWS      !Growing Degree Days (see SUEWS_DailyState.f95)
   REAL,OPTIONAL,DIMENSION(ims:ime,12,jms:jme),INTENT(INOUT)                :: HDD_SUEWS      !Growing Degree Days (see SUEWS_DailyState.f95)
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: state_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: soilmoist_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: surf_var_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: landusef_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: alb_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: emis_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: qn1_av_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: qn1_s_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: dqndt_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: dqnsdt_SUEWS
   REAL,OPTIONAL,DIMENSION(ims:ime,7,jms:jme),INTENT(INOUT)                 :: MeltWaterStore
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: SnowAlb
   REAL,OPTIONAL,DIMENSION(ims:ime,9,jms:jme),INTENT(INOUT)                 :: WUDay
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: z0m_in
   REAL,OPTIONAL,DIMENSION(ims:ime,jms:jme),INTENT(INOUT)                   :: zdm_in
```

Lines 2501-2518 are added:
``` Fortran
     CASE (SUEWSSCHEME) ! add for SUEWS by Zhenkun Li, 6/6/2018

       IF (PRESENT(qv_curr)                            .AND.    &
           PRESENT(capg)        .AND.    &
                                                      .TRUE. ) THEN
           DO j=j_start(ij),j_end(ij)
           DO i=i_start(ij),i_end(ij)
     !          CQS2 ACCOUNTS FOR MAVAIL FOR SFCDIAGS 2M Q
              CQS2(I,J)= CQS2(I,J)*MAVAIL(I,J)
           ENDDO
           ENDDO

           IF ( FRACTIONAL_SEAICE == 1 ) THEN
              CALL wrf_error_fatal('SUEWS scheme cannot be used with fractional seaice')
           ENDIF

WRITE( message,* ) ' calling suewsdrv',sf_surface_physics
call wrf_debug(100, message)

```

Lines 2527-2557 are added:
``` Fortran
          CALL suewsdrv(year, day_int, hour, minute, second, xtime, &
             t_phy, qv_curr, p8w, u_phy, v_phy, dz8w, swdown,      &
             psfc, rainbl, ht,                                     &
             hfx, qfx, lh, tsk, qsfc, chklowq,                     &
             LAI_SUEWS,                                            &
             albDecTr_SUEWS,                                       &
             albEveTr_SUEWS,                                       &
             albGrass_SUEWS,                                       &
             DecidCap_SUEWS,                                       &
             porosity_SUEWS,                                       &
             GDD_SUEWS,                                            &
             HDD_SUEWS,                                            &
             state_SUEWS,                                          &
             soilmoist_SUEWS,                                      &
             surf_var_SUEWS,                                       &
             landusef_SUEWS,                                       &
             alb_SUEWS,                                            &
             emis_SUEWS,                                           &
             qn1_av_SUEWS,                                         &
             qn1_s_SUEWS,                                          &
             dqndt_SUEWS,                                          &
             dqnsdt_SUEWS,                                         &
             MeltWaterStore,                                       &
             SnowAlb,                                              &
             WUDay,                                                &
             z0m_in,                                               &
             zdm_in,                                               &
             XLONG, XLAT, DT, DT_PREV, DX,                         &
             ids,ide, jds,jde, kds,kde,                            &
             ims,ime, jms,jme, kms,kme,                            &
             i_start(ij),i_end(ij), j_start(ij),j_end(ij), kts, kte)
```

## phys/module_sf_suews.F

It is the interface module created by this project.

This file can be generated by using [`Fortran-processor/gen_suewsdrv.py`](../../blob/master/Fortran-processor/gen_suewsdrv.py):
``` bash
# assume you are at the root of this project dir
cd Fortran-processor
python gen_suewsdrv.py
```
`module_sf_suewsdrv.F` will be generated under `Fortran-processor`

See the `gen_suewsdrv.py` for details.

## phys/
`module_sf_suews.F` and `module_sf_suewsdrv.F` should be copied to `phys/`

## phys/Makefile
`module_sf_suews.o` and `module_sf_suewsdrv.o` should be added in the list of Modules in the phys\Makefile

