


/dts-v1/;

/ {
	#address-cells = <0x1>;
	#size-cells = <0x1>;
	model = "Variscite i.MX7 DUAL Smart Device Board";
	compatible = "fsl,imx7d-var-som", "fsl,imx7d";

	chosen {
	};

	aliases {
		gpio0 = "/soc/aips-bus@30000000/gpio@30200000";
		gpio1 = "/soc/aips-bus@30000000/gpio@30210000";
		gpio2 = "/soc/aips-bus@30000000/gpio@30220000";
		gpio3 = "/soc/aips-bus@30000000/gpio@30230000";
		gpio4 = "/soc/aips-bus@30000000/gpio@30240000";
		gpio5 = "/soc/aips-bus@30000000/gpio@30250000";
		gpio6 = "/soc/aips-bus@30000000/gpio@30260000";
		i2c0 = "/soc/aips-bus@30800000/i2c@30a20000";
		i2c1 = "/soc/aips-bus@30800000/i2c@30a30000";
		i2c2 = "/soc/aips-bus@30800000/i2c@30a40000";
		i2c3 = "/soc/aips-bus@30800000/i2c@30a50000";
		mmc0 = "/soc/aips-bus@30800000/usdhc@30b40000";
		mmc1 = "/soc/aips-bus@30800000/usdhc@30b50000";
		mmc2 = "/soc/aips-bus@30800000/usdhc@30b60000";
		serial0 = "/soc/aips-bus@30800000/spba-bus@30800000/serial@30860000";
		serial1 = "/soc/aips-bus@30800000/spba-bus@30800000/serial@30890000";
		serial2 = "/soc/aips-bus@30800000/spba-bus@30800000/serial@30880000";
		serial3 = "/soc/aips-bus@30800000/serial@30a60000";
		serial4 = "/soc/aips-bus@30800000/serial@30a70000";
		serial5 = "/soc/aips-bus@30800000/serial@30a80000";
		serial6 = "/soc/aips-bus@30800000/serial@30a90000";
		spi0 = "/soc/aips-bus@30800000/spba-bus@30800000/ecspi@30820000";
		spi1 = "/soc/aips-bus@30800000/spba-bus@30800000/ecspi@30830000";
		spi2 = "/soc/aips-bus@30800000/spba-bus@30800000/ecspi@30840000";
		spi3 = "/soc/aips-bus@30400000/ecspi@30630000";
	};

	memory {
		device_type = "memory";
		reg = <0x80000000 0x80000000>;
	};

	cpus {
		#address-cells = <0x1>;
		#size-cells = <0x0>;

		cpu@0 {
			compatible = "arm,cortex-a7";
			device_type = "cpu";
			reg = <0x0>;
			operating-points = <0xf32a0 0x106738 0xc15c0 0xee098>;
			clock-latency = <0xee6c>;
			clocks = <0x1 0x3e 0x1 0x3f 0x1 0x2 0x1 0x6>;
			clock-names = "arm", "arm_root_src", "pll_arm", "pll_sys_main";
			arm-supply = <0x2>;
			linux,phandle = <0xf>;
			phandle = <0xf>;
		};

		cpu@1 {
			compatible = "arm,cortex-a7";
			device_type = "cpu";
			reg = <0x1>;
			linux,phandle = <0x11>;
			phandle = <0x11>;
		};
	};

	interrupt-controller@31001000 {
		compatible = "arm,cortex-a7-gic";
		#interrupt-cells = <0x3>;
		interrupt-controller;
		reg = <0x31001000 0x1000 0x31002000 0x100>;
		interrupt-parent = <0x3>;
		linux,phandle = <0x3>;
		phandle = <0x3>;
	};

	clocks {
		#address-cells = <0x1>;
		#size-cells = <0x0>;

		clock@0 {
			compatible = "fixed-clock";
			reg = <0x0>;
			#clock-cells = <0x0>;
			clock-frequency = <0x8000>;
			clock-output-names = "ckil";
			linux,phandle = <0x1e>;
			phandle = <0x1e>;
		};

		clock@1 {
			compatible = "fixed-clock";
			reg = <0x1>;
			#clock-cells = <0x0>;
			clock-frequency = <0x16e3600>;
			clock-output-names = "osc";
			linux,phandle = <0x1f>;
			phandle = <0x1f>;
		};
	};

	timer {
		compatible = "arm,armv7-timer";
		arm,cpu-registers-not-fw-configured;
		interrupts = <0x1 0xd 0xf08 0x1 0xe 0xf08>;
		interrupt-parent = <0x3>;
		clock-frequency = <0x7a1200>;
	};

	etr@0,30086000 {
		compatible = "arm,coresight-tmc", "arm,primecell";
		reg = <0x30086000 0x1000>;
		coresight-default-sink;
		clocks = <0x1 0x4a>;
		clock-names = "apb_pclk";

		port {

			endpoint {
				slave-mode;
				remote-endpoint = <0x4>;
				linux,phandle = <0x6>;
				phandle = <0x6>;
			};
		};
	};

	tpiu@0,30087000 {
		compatible = "arm,coresight-tpiu", "arm,primecell";
		reg = <0x30087000 0x1000>;
		clocks = <0x1 0x4a>;
		clock-names = "apb_pclk";

		port {

			endpoint@0 {
				slave-mode;
				remote-endpoint = <0x4>;
				linux,phandle = <0x5>;
				phandle = <0x5>;
			};
		};
	};

	replicator {
		compatible = "arm,coresight-replicator";

		ports {
			#address-cells = <0x1>;
			#size-cells = <0x0>;

			port@0 {
				reg = <0x0>;

				endpoint {
					remote-endpoint = <0x5>;
				};
			};

			port@1 {
				reg = <0x1>;

				endpoint {
					remote-endpoint = <0x6>;
					linux,phandle = <0x4>;
					phandle = <0x4>;
				};
			};

			port@2 {
				reg = <0x0>;

				endpoint {
					slave-mode;
					remote-endpoint = <0x7>;
					linux,phandle = <0x9>;
					phandle = <0x9>;
				};
			};
		};
	};

	etf@0,30084000 {
		compatible = "arm,coresight-tmc", "arm,primecell";
		reg = <0x30084000 0x1000>;
		clocks = <0x1 0x4a>;
		clock-names = "apb_pclk";

		ports {
			#address-cells = <0x1>;
			#size-cells = <0x0>;

			port@0 {
				reg = <0x0>;

				endpoint {
					slave-mode;
					remote-endpoint = <0x8>;
					linux,phandle = <0xb>;
					phandle = <0xb>;
				};
			};

			port@1 {
				reg = <0x0>;

				endpoint {
					remote-endpoint = <0x9>;
					linux,phandle = <0x7>;
					phandle = <0x7>;
				};
			};
		};
	};

	funnel@1,30083000 {
		compatible = "arm,coresight-funnel", "arm,primecell";
		reg = <0x30083000 0x1000>;
		clocks = <0x1 0x4a>;
		clock-names = "apb_pclk";

		ports {
			#address-cells = <0x1>;
			#size-cells = <0x0>;

			port@0 {
				reg = <0x0>;

				endpoint {
					slave-mode;
					remote-endpoint = <0xa>;
					linux,phandle = <0xe>;
					phandle = <0xe>;
				};
			};

			port@1 {
				reg = <0x1>;

				endpoint {
					slave-mode;
				};
			};

			port@2 {
				reg = <0x0>;

				endpoint {
					remote-endpoint = <0xb>;
					linux,phandle = <0x8>;
					phandle = <0x8>;
				};
			};
		};
	};

	funnel@0,30041000 {
		compatible = "arm,coresight-funnel", "arm,primecell";
		reg = <0x30041000 0x1000>;
		clocks = <0x1 0x4a>;
		clock-names = "apb_pclk";

		ports {
			#address-cells = <0x1>;
			#size-cells = <0x0>;

			port@0 {
				reg = <0x0>;

				endpoint {
					slave-mode;
					remote-endpoint = <0xc>;
					linux,phandle = <0x10>;
					phandle = <0x10>;
				};
			};

			port@1 {
				reg = <0x1>;

				endpoint {
					slave-mode;
					remote-endpoint = <0xd>;
					linux,phandle = <0x12>;
					phandle = <0x12>;
				};
			};

			port@2 {
				reg = <0x0>;

				endpoint {
					remote-endpoint = <0xe>;
					linux,phandle = <0xa>;
					phandle = <0xa>;
				};
			};
		};
	};

	etm@0,3007c000 {
		compatible = "arm,coresight-etm3x", "arm,primecell";
		reg = <0x3007c000 0x1000>;
		cpu = <0xf>;
		clocks = <0x1 0x4a>;
		clock-names = "apb_pclk";

		port {

			endpoint {
				remote-endpoint = <0x10>;
				linux,phandle = <0xc>;
				phandle = <0xc>;
			};
		};
	};

	etm@1,3007d000 {
		compatible = "arm,coresight-etm3x", "arm,primecell";
		reg = <0x3007d000 0x1000>;
		arm,primecell-periphid = <0xbb956>;
		cpu = <0x11>;
		clocks = <0x1 0x4a>;
		clock-names = "apb_pclk";

		port {

			endpoint {
				remote-endpoint = <0x12>;
				linux,phandle = <0xd>;
				phandle = <0xd>;
			};
		};
	};

	reserved-memory {
		#address-cells = <0x1>;
		#size-cells = <0x1>;
		ranges;

		linux,cma {
			compatible = "shared-dma-pool";
			reusable;
			size = <0x14000000>;
			linux,cma-default;
		};
	};

	soc {
		#address-cells = <0x1>;
		#size-cells = <0x1>;
		compatible = "simple-bus";
		interrupt-parent = <0x13>;
		ranges;

		busfreq {
			compatible = "fsl,imx_busfreq";
			fsl,max_ddr_freq = <0x1fc4ef40>;
			clocks = <0x1 0x0 0x1 0x4b 0x1 0x5b 0x1 0xf 0x1 0x63 0x1 0x6b 0x1 0x30 0x1 0x6a 0x1 0x15 0x1 0x12 0x1 0x5a 0x1 0x4d>;
			clock-names = "osc", "axi_sel", "ahb_sel", "pfd0_392m", "dram_root", "dram_alt_sel", "pll_dram", "dram_alt_root", "pfd2_270m", "pfd1_332m", "ahb", "axi";
			interrupts = <0x0 0x70 0x4 0x0 0x71 0x4>;
			interrupt-names = "irq_busfreq_0", "irq_busfreq_1";
		};

		caam-sm@00100000 {
			compatible = "fsl,imx7d-caam-sm", "fsl,imx6q-caam-sm";
			reg = <0x100000 0x3fff>;
		};

		caam_secvio {
			compatible = "fsl,imx7d-caam-secvio", "fsl,imx6q-caam-secvio";
			interrupts = <0x0 0x14 0x4>;
			jtag-tamper = "disabled";
			watchdog-tamper = "enabled";
			internal-boot-tamper = "enabled";
			external-pin-tamper = "disabled";
		};

		pmu {
			compatible = "arm,cortex-a7-pmu";
			interrupts = <0x0 0x5c 0x4>;
			status = "disabled";
		};

		sram@00900000 {
			compatible = "fsl,ddr-lpm-sram";
			reg = <0x900000 0x1000>;
			clocks = <0x1 0x19f>;
		};

		sram@901000 {
			compatible = "mmio-sram";
			reg = <0x901000 0x1f000>;
			clocks = <0x1 0x19f>;
			linux,phandle = <0x59>;
			phandle = <0x59>;
		};

		sram@00180000 {
			compatible = "fsl,lpm-sram";
			reg = <0x180000 0x8000>;
			clocks = <0x1 0x1a0>;
			status = "disabled";
		};

		sram-mf@00900000 {
			compatible = "fsl,mega-fast-sram";
			reg = <0x900000 0x20000>;
			clocks = <0x1 0x19f>;
		};

		dma-apbh@33000000 {
			compatible = "fsl,imx7d-dma-apbh", "fsl,imx28-dma-apbh";
			reg = <0x33000000 0x2000>;
			interrupts = <0x0 0xc 0x4 0x0 0xc 0x4 0x0 0xc 0x4 0x0 0xc 0x4>;
			interrupt-names = "gpmi0", "gpmi1", "gpmi2", "gpmi3";
			#dma-cells = <0x1>;
			dma-channels = <0x4>;
			clocks = <0x1 0x56 0x1 0xb6>;
			clock-names = "dma_apbh_bch", "dma_apbh_io";
			linux,phandle = <0x14>;
			phandle = <0x14>;
		};

		gpmi-nand@33002000 {
			compatible = "fsl,imx7d-gpmi-nand";
			#address-cells = <0x1>;
			#size-cells = <0x1>;
			reg = <0x33002000 0x2000 0x33004000 0x4000>;
			reg-names = "gpmi-nand", "bch";
			interrupts = <0x0 0xe 0x4>;
			interrupt-names = "bch";
			clocks = <0x1 0xb6 0x1 0x56>;
			clock-names = "gpmi_io", "gpmi_bch_apb";
			dmas = <0x14 0x0>;
			dma-names = "rx-tx";
			status = "disabled";
		};

		aips-bus@30000000 {
			compatible = "fsl,aips-bus", "simple-bus";
			#address-cells = <0x1>;
			#size-cells = <0x1>;
			reg = <0x30000000 0x400000>;
			ranges;

			gpio@30200000 {
				compatible = "fsl,imx7d-gpio", "fsl,imx35-gpio";
				reg = <0x30200000 0x10000>;
				interrupts = <0x0 0x40 0x4 0x0 0x41 0x4>;
				gpio-controller;
				#gpio-cells = <0x2>;
				interrupt-controller;
				#interrupt-cells = <0x2>;
				linux,phandle = <0x30>;
				phandle = <0x30>;
			};

			gpio@30210000 {
				compatible = "fsl,imx7d-gpio", "fsl,imx35-gpio";
				reg = <0x30210000 0x10000>;
				interrupts = <0x0 0x42 0x4 0x0 0x43 0x4>;
				gpio-controller;
				#gpio-cells = <0x2>;
				interrupt-controller;
				#interrupt-cells = <0x2>;
				linux,phandle = <0x3f>;
				phandle = <0x3f>;
			};

			gpio@30220000 {
				compatible = "fsl,imx7d-gpio", "fsl,imx35-gpio";
				reg = <0x30220000 0x10000>;
				interrupts = <0x0 0x44 0x4 0x0 0x45 0x4>;
				gpio-controller;
				#gpio-cells = <0x2>;
				interrupt-controller;
				#interrupt-cells = <0x2>;
			};

			gpio@30230000 {
				compatible = "fsl,imx7d-gpio", "fsl,imx35-gpio";
				reg = <0x30230000 0x10000>;
				interrupts = <0x0 0x46 0x4 0x0 0x47 0x4>;
				gpio-controller;
				#gpio-cells = <0x2>;
				interrupt-controller;
				#interrupt-cells = <0x2>;
				linux,phandle = <0x2f>;
				phandle = <0x2f>;
			};

			gpio@30240000 {
				compatible = "fsl,imx7d-gpio", "fsl,imx35-gpio";
				reg = <0x30240000 0x10000>;
				interrupts = <0x0 0x48 0x4 0x0 0x49 0x4>;
				gpio-controller;
				#gpio-cells = <0x2>;
				interrupt-controller;
				#interrupt-cells = <0x2>;
				linux,phandle = <0x4d>;
				phandle = <0x4d>;
			};

			gpio@30250000 {
				compatible = "fsl,imx7d-gpio", "fsl,imx35-gpio";
				reg = <0x30250000 0x10000>;
				interrupts = <0x0 0x4a 0x4 0x0 0x4b 0x4>;
				gpio-controller;
				#gpio-cells = <0x2>;
				interrupt-controller;
				#interrupt-cells = <0x2>;
			};

			gpio@30260000 {
				compatible = "fsl,imx7d-gpio", "fsl,imx35-gpio";
				reg = <0x30260000 0x10000>;
				interrupts = <0x0 0x4c 0x4 0x0 0x4d 0x4>;
				gpio-controller;
				#gpio-cells = <0x2>;
				interrupt-controller;
				#interrupt-cells = <0x2>;
			};

			lpsr-gpr@30270000 {
				compatible = "fsl,imx7d-lpsr-gpr";
				reg = <0x30270000 0x10000>;
			};

			wdog@30280000 {
				compatible = "fsl,imx7d-wdt", "fsl,imx21-wdt";
				reg = <0x30280000 0x10000>;
				interrupts = <0x0 0x4e 0x4>;
				clocks = <0x1 0x142>;
				pinctrl-names = "default";
				pinctrl-0 = <0x15>;
				fsl,wdog_b;
			};

			wdog@30290000 {
				compatible = "fsl,imx7d-wdt", "fsl,imx21-wdt";
				reg = <0x30290000 0x10000>;
				interrupts = <0x0 0x4f 0x4>;
				clocks = <0x1 0x1a1>;
				status = "disabled";
			};

			wdog@302a0000 {
				compatible = "fsl,imx7d-wdt", "fsl,imx21-wdt";
				reg = <0x302a0000 0x10000>;
				interrupts = <0x0 0xa 0x4>;
				clocks = <0x1 0x1a2>;
				status = "disabled";
			};

			wdog@302b0000 {
				compatible = "fsl,imx7d-wdt", "fsl,imx21-wdt";
				reg = <0x302b0000 0x10000>;
				interrupts = <0x0 0x6d 0x4>;
				clocks = <0x1 0x1a3>;
				status = "disabled";
			};

			iomuxc-lpsr@302c0000 {
				compatible = "fsl,imx7d-iomuxc-lpsr";
				reg = <0x302c0000 0x10000>;
				fsl,input-sel = <0x16>;
				pinctrl-names = "default";
				pinctrl-0 = <0x17 0x18>;

				imx7d-sdb {

					hoggrp-2 {
						fsl,pins = <0x14 0x44 0x0 0x0 0x0 0x14>;
						linux,phandle = <0x17>;
						phandle = <0x17>;
					};

					pwm2grp {
						fsl,pins = <0x8 0x38 0x0 0x1 0x0 0x110b0>;
						linux,phandle = <0x23>;
						phandle = <0x23>;
					};

					usbotg2-2 {
						fsl,pins = <0x1c 0x4c 0x0 0x0 0x0 0x14>;
						linux,phandle = <0x18>;
						phandle = <0x18>;
					};

					wdoggrp {
						fsl,pins = <0x0 0x30 0x0 0x3 0x0 0x74>;
						linux,phandle = <0x15>;
						phandle = <0x15>;
					};

					sai1grp_mclk {
						fsl,pins = <0x4 0x34 0x0 0x3 0x0 0x1f>;
						linux,phandle = <0x36>;
						phandle = <0x36>;
					};

					wlangrp {
						fsl,pins = <0x10 0x40 0x0 0x0 0x0 0x59 0xc 0x3c 0x0 0x4 0x0 0xb0>;
						linux,phandle = <0x4f>;
						phandle = <0x4f>;
					};

					wlangrp_sleep {
						fsl,pins = <0x10 0x40 0x0 0x0 0x0 0x14 0xc 0x3c 0x0 0x4 0x0 0x14>;
						linux,phandle = <0x53>;
						phandle = <0x53>;
					};
				};
			};

			gpt@302d0000 {
				compatible = "fsl,imx7d-gpt", "fsl,imx31-gpt";
				reg = <0x302d0000 0x10000>;
				interrupts = <0x0 0x37 0x4>;
				clocks = <0x1 0x12e 0x1 0x12e 0x1 0x19e>;
				clock-names = "ipg", "per", "osc_per";
			};

			gpt@302e0000 {
				compatible = "fsl,imx7d-gpt", "fsl,imx31-gpt";
				reg = <0x302e0000 0x10000>;
				interrupts = <0x0 0x36 0x4>;
				clocks = <0x1 0x19d 0x1 0x132>;
				clock-names = "ipg", "per";
				status = "disabled";
			};

			gpt@302f0000 {
				compatible = "fsl,imx7d-gpt", "fsl,imx31-gpt";
				reg = <0x302f0000 0x10000>;
				interrupts = <0x0 0x35 0x4>;
				clocks = <0x1 0x19d 0x1 0x136>;
				clock-names = "ipg", "per";
				status = "disabled";
			};

			gpt@30300000 {
				compatible = "fsl,imx7d-gpt", "fsl,imx31-gpt";
				reg = <0x30300000 0x10000>;
				interrupts = <0x0 0x34 0x4>;
				clocks = <0x1 0x19d 0x1 0x13a>;
				clock-names = "ipg", "per";
				status = "disabled";
			};

			kpp@30320000 {
				compatible = "fsl,imx7d-kpp", "fsl,imx21-kpp";
				reg = <0x30320000 0x10000>;
				interrupts = <0x0 0x50 0x4>;
				clocks = <0x1 0x19d>;
				status = "disabled";
			};

			iomuxc@30330000 {
				compatible = "fsl,imx7d-iomuxc";
				reg = <0x30330000 0x10000>;
				pinctrl-names = "default";
				pinctrl-0 = <0x19>;
				linux,phandle = <0x16>;
				phandle = <0x16>;

				imx7d-sdb {

					hoggrp-1 {
						fsl,pins = <0x2c 0x284 0x0 0x0 0x0 0x80000000 0xac 0x31c 0x0 0x5 0x0 0x80000000 0x1b4 0x424 0x0 0x5 0x0 0x59 0x134 0x3a4 0x0 0x5 0x0 0x59 0x1c 0x274 0x0 0x0 0x0 0x59 0x24 0x27c 0x0 0x0 0x0 0x59 0x28 0x280 0x0 0x0 0x0 0x59 0x18c 0x3fc 0x0 0x6 0x0 0xb0>;
						linux,phandle = <0x19>;
						phandle = <0x19>;
					};

					gpio_keysgrp {
						fsl,pins = <0xa4 0x314 0x0 0x5 0x0 0x32 0xa8 0x318 0x0 0x5 0x0 0x32 0x20 0x278 0x0 0x0 0x0 0x32>;
						linux,phandle = <0x63>;
						phandle = <0x63>;
					};

					pciegrp {
						fsl,pins = <0xb0 0x320 0x0 0x5 0x0 0x79>;
						linux,phandle = <0x5e>;
						phandle = <0x5e>;
					};

					mipi_dsi_reset_grp {
						fsl,pins = <0x20c 0x47c 0x0 0x5 0x0 0x1b>;
					};

					ecspi1grp {
						fsl,pins = <0x170 0x3e0 0x528 0x0 0x1 0x2 0x16c 0x3dc 0x52c 0x0 0x1 0x2 0x168 0x3d8 0x524 0x0 0x1 0x2 0x174 0x3e4 0x0 0x5 0x0 0x2>;
						linux,phandle = <0x2d>;
						phandle = <0x2d>;
					};

					ecspi1grp_sleep {
						fsl,pins = <0x170 0x3e0 0x0 0x5 0x0 0x14 0x16c 0x3dc 0x0 0x5 0x0 0x14 0x168 0x3d8 0x0 0x5 0x0 0x14 0x174 0x3e4 0x0 0x4 0x0 0x14>;
						linux,phandle = <0x2e>;
						phandle = <0x2e>;
					};

					ecspi2grp {
						fsl,pins = <0x180 0x3f0 0x538 0x0 0x0 0x2 0x17c 0x3ec 0x53c 0x0 0x0 0x2 0x178 0x3e8 0x534 0x0 0x0 0x2 0x184 0x3f4 0x0 0x5 0x0 0x2>;
						linux,phandle = <0x31>;
						phandle = <0x31>;
					};

					enet1grp {
						fsl,pins = <0x1ac 0x41c 0x568 0x1 0x2 0x3 0x1b0 0x420 0x0 0x1 0x0 0x3 0x258 0x4c8 0x0 0x0 0x0 0x1 0x244 0x4b4 0x0 0x0 0x0 0x1 0x248 0x4b8 0x0 0x0 0x0 0x1 0x24c 0x4bc 0x0 0x0 0x0 0x1 0x250 0x4c0 0x0 0x0 0x0 0x1 0x254 0x4c4 0x0 0x0 0x0 0x1 0x240 0x4b0 0x0 0x0 0x0 0x1 0x22c 0x49c 0x0 0x0 0x0 0x1 0x230 0x4a0 0x0 0x0 0x0 0x1 0x234 0x4a4 0x0 0x0 0x0 0x1 0x238 0x4a8 0x0 0x0 0x0 0x1 0x23c 0x4ac 0x0 0x0 0x0 0x1>;
						linux,phandle = <0x5a>;
						phandle = <0x5a>;
					};

					enet2grp {
						fsl,pins = <0xa0 0x310 0x0 0x2 0x0 0x1 0x8c 0x2fc 0x0 0x2 0x0 0x1 0x90 0x300 0x0 0x2 0x0 0x1 0x94 0x304 0x0 0x2 0x0 0x1 0x98 0x308 0x0 0x2 0x0 0x1 0x9c 0x30c 0x0 0x2 0x0 0x1 0x88 0x2f8 0x578 0x2 0x0 0x1 0x74 0x2e4 0x0 0x2 0x0 0x1 0x78 0x2e8 0x0 0x2 0x0 0x1 0x7c 0x2ec 0x0 0x2 0x0 0x1 0x80 0x2f0 0x0 0x2 0x0 0x1 0x84 0x2f4 0x0 0x2 0x0 0x1>;
						linux,phandle = <0x5c>;
						phandle = <0x5c>;
					};

					flexcan2grp {
						fsl,pins = <0x158 0x3c8 0x4e0 0x2 0x1 0x59 0x15c 0x3cc 0x0 0x2 0x0 0x59>;
						linux,phandle = <0x38>;
						phandle = <0x38>;
					};

					i2c1grp {
						fsl,pins = <0x14c 0x3bc 0x5d8 0x0 0x1 0x4000007f 0x148 0x3b8 0x5d4 0x0 0x1 0x4000007f>;
						linux,phandle = <0x3a>;
						phandle = <0x3a>;
					};

					i2c2grp {
						fsl,pins = <0x154 0x3c4 0x5e0 0x0 0x1 0x4000007f 0x150 0x3c0 0x5dc 0x0 0x1 0x4000007f>;
						linux,phandle = <0x3b>;
						phandle = <0x3b>;
					};

					i2c3grp {
						fsl,pins = <0x15c 0x3cc 0x5e8 0x0 0x2 0x4000007f 0x158 0x3c8 0x5e4 0x0 0x2 0x4000007f>;
					};

					i2c4grp {
						fsl,pins = <0x164 0x3d4 0x5f0 0x0 0x2 0x4000007f 0x160 0x3d0 0x5ec 0x0 0x2 0x4000007f>;
						linux,phandle = <0x3e>;
						phandle = <0x3e>;
					};

					lcdifdatgrp {
						fsl,pins = <0xc8 0x338 0x0 0x5 0x0 0x79 0xd0 0x340 0x640 0x0 0x2 0x79 0xd4 0x344 0x644 0x0 0x2 0x79 0x44 0x2b4 0x648 0x6 0x0 0x79 0x48 0x2b8 0x64c 0x6 0x0 0x79 0x4c 0x2bc 0x650 0x6 0x0 0x79 0x50 0x2c0 0x654 0x6 0x0 0x79 0x5c 0x2cc 0x660 0x6 0x0 0x79 0x60 0x2d0 0x664 0x6 0x0 0x79 0x64 0x2d4 0x668 0x6 0x0 0x79 0x68 0x2d8 0x66c 0x6 0x0 0x79 0x6c 0x2dc 0x670 0x6 0x0 0x79 0x70 0x2e0 0x674 0x6 0x0 0x79 0x110 0x380 0x680 0x0 0x2 0x79 0x114 0x384 0x684 0x0 0x2 0x79 0x118 0x388 0x688 0x0 0x2 0x79 0x11c 0x38c 0x68c 0x0 0x2 0x79 0x120 0x390 0x690 0x0 0x2 0x79 0x124 0x394 0x694 0x0 0x2 0x79>;
						linux,phandle = <0x25>;
						phandle = <0x25>;
					};

					lcdifctrlgrp {
						fsl,pins = <0x34 0x2a4 0x0 0x7 0x0 0x79 0x3c 0x2ac 0x698 0x7 0x0 0x79 0x40 0x2b0 0x0 0x7 0x0 0x79 0x38 0x2a8 0x0 0x7 0x0 0x79>;
						linux,phandle = <0x26>;
						phandle = <0x26>;
					};

					sai1grp {
						fsl,pins = <0x260 0x4d0 0x6a8 0x2 0x1 0x1f 0x264 0x4d4 0x6ac 0x2 0x1 0x1f 0x268 0x4d8 0x0 0x2 0x0 0x30 0x25c 0x4cc 0x6a0 0x2 0x1 0x1f>;
						linux,phandle = <0x35>;
						phandle = <0x35>;
					};

					sai2grp {
						fsl,pins = <0x220 0x490 0x6bc 0x0 0x1 0x1f 0x21c 0x48c 0x6c0 0x0 0x1 0x1f 0x228 0x498 0x0 0x0 0x0 0x30 0x224 0x494 0x6b4 0x0 0x1 0x1f>;
						linux,phandle = <0x37>;
						phandle = <0x37>;
					};

					tsc2046_pendown {
						fsl,pins = <0x18 0x270 0x0 0x0 0x0 0x59>;
					};

					uart1grp {
						fsl,pins = <0x12c 0x39c 0x0 0x0 0x0 0x79 0x128 0x398 0x6f4 0x0 0x0 0x79>;
						linux,phandle = <0x32>;
						phandle = <0x32>;
					};

					uart2grp {
						fsl,pins = <0xb8 0x328 0x0 0x4 0x0 0x79 0xb4 0x324 0x6fc 0x4 0x0 0x79 0xc0 0x330 0x0 0x4 0x0 0x79 0xbc 0x32c 0x6f8 0x4 0x0 0x79>;
						linux,phandle = <0x33>;
						phandle = <0x33>;
					};

					uart3grp {
						fsl,pins = <0x13c 0x3ac 0x0 0x0 0x0 0x79 0x138 0x3a8 0x704 0x0 0x2 0x79 0x144 0x3b4 0x0 0x0 0x0 0x79 0x140 0x3b0 0x700 0x0 0x2 0x79>;
						linux,phandle = <0x34>;
						phandle = <0x34>;
					};

					usdhc1_gpiogrp {
						fsl,pins = <0x188 0x3f8 0x0 0x5 0x0 0x59 0x190 0x400 0x0 0x5 0x0 0x59 0x14 0x26c 0x0 0x1 0x0 0x59>;
						linux,phandle = <0x4a>;
						phandle = <0x4a>;
					};

					usdhc1grp {
						fsl,pins = <0x198 0x408 0x0 0x0 0x0 0x59 0x194 0x404 0x0 0x0 0x0 0x19 0x19c 0x40c 0x0 0x0 0x0 0x59 0x1a0 0x410 0x0 0x0 0x0 0x59 0x1a4 0x414 0x0 0x0 0x0 0x59 0x1a8 0x418 0x0 0x0 0x0 0x59>;
						linux,phandle = <0x49>;
						phandle = <0x49>;
					};

					usdhc1grp_100mhz {
						fsl,pins = <0x198 0x408 0x0 0x0 0x0 0x5a 0x194 0x404 0x0 0x0 0x0 0x1a 0x19c 0x40c 0x0 0x0 0x0 0x5a 0x1a0 0x410 0x0 0x0 0x0 0x5a 0x1a4 0x414 0x0 0x0 0x0 0x5a 0x1a8 0x418 0x0 0x0 0x0 0x5a>;
						linux,phandle = <0x4b>;
						phandle = <0x4b>;
					};

					usdhc1grp_200mhz {
						fsl,pins = <0x198 0x408 0x0 0x0 0x0 0x5b 0x194 0x404 0x0 0x0 0x0 0x1b 0x19c 0x40c 0x0 0x0 0x0 0x5b 0x1a0 0x410 0x0 0x0 0x0 0x5b 0x1a4 0x414 0x0 0x0 0x0 0x5b 0x1a8 0x418 0x0 0x0 0x0 0x5b>;
						linux,phandle = <0x4c>;
						phandle = <0x4c>;
					};

					usdhc2grp_sleep {
						fsl,pins = <0x1bc 0x42c 0x0 0x5 0x0 0x14 0x1b8 0x428 0x0 0x5 0x0 0x14 0x1c0 0x430 0x0 0x5 0x0 0x14 0x1c4 0x434 0x0 0x5 0x0 0x14 0x1c8 0x438 0x0 0x5 0x0 0x14 0x1cc 0x43c 0x0 0x5 0x0 0x14>;
						linux,phandle = <0x52>;
						phandle = <0x52>;
					};

					usdhc2grp {
						fsl,pins = <0x1bc 0x42c 0x0 0x0 0x0 0x59 0x1b8 0x428 0x0 0x0 0x0 0x19 0x1c0 0x430 0x0 0x0 0x0 0x59 0x1c4 0x434 0x0 0x0 0x0 0x59 0x1c8 0x438 0x0 0x0 0x0 0x59 0x1cc 0x43c 0x0 0x0 0x0 0x59>;
						linux,phandle = <0x4e>;
						phandle = <0x4e>;
					};

					usdhc2grp_100mhz {
						fsl,pins = <0x1bc 0x42c 0x0 0x0 0x0 0x5a 0x1b8 0x428 0x0 0x0 0x0 0x1a 0x1c0 0x430 0x0 0x0 0x0 0x5a 0x1c4 0x434 0x0 0x0 0x0 0x5a 0x1c8 0x438 0x0 0x0 0x0 0x5a 0x1cc 0x43c 0x0 0x0 0x0 0x5a>;
						linux,phandle = <0x50>;
						phandle = <0x50>;
					};

					usdhc2grp_200mhz {
						fsl,pins = <0x1bc 0x42c 0x0 0x0 0x0 0x5b 0x1b8 0x428 0x0 0x0 0x0 0x1b 0x1c0 0x430 0x0 0x0 0x0 0x5b 0x1c4 0x434 0x0 0x0 0x0 0x5b 0x1c8 0x438 0x0 0x0 0x0 0x5b 0x1cc 0x43c 0x0 0x0 0x0 0x5b>;
						linux,phandle = <0x51>;
						phandle = <0x51>;
					};

					usdhc3grp {
						fsl,pins = <0x1d4 0x444 0x0 0x0 0x0 0x59 0x1d0 0x440 0x0 0x0 0x0 0x19 0x1d8 0x448 0x0 0x0 0x0 0x59 0x1dc 0x44c 0x0 0x0 0x0 0x59 0x1e0 0x450 0x0 0x0 0x0 0x59 0x1e4 0x454 0x0 0x0 0x0 0x59 0x1e8 0x458 0x0 0x0 0x0 0x59 0x1ec 0x45c 0x0 0x0 0x0 0x59 0x1f0 0x460 0x0 0x0 0x0 0x59 0x1f4 0x464 0x0 0x0 0x0 0x59>;
						linux,phandle = <0x55>;
						phandle = <0x55>;
					};

					usdhc3grp_100mhz {
						fsl,pins = <0x1d4 0x444 0x0 0x0 0x0 0x5a 0x1d0 0x440 0x0 0x0 0x0 0x1a 0x1d8 0x448 0x0 0x0 0x0 0x5a 0x1dc 0x44c 0x0 0x0 0x0 0x5a 0x1e0 0x450 0x0 0x0 0x0 0x5a 0x1e4 0x454 0x0 0x0 0x0 0x5a 0x1e8 0x458 0x0 0x0 0x0 0x5a 0x1ec 0x45c 0x0 0x0 0x0 0x5a 0x1f0 0x460 0x0 0x0 0x0 0x5a 0x1f4 0x464 0x0 0x0 0x0 0x5a>;
						linux,phandle = <0x56>;
						phandle = <0x56>;
					};

					usdhc3grp_200mhz {
						fsl,pins = <0x1d4 0x444 0x0 0x0 0x0 0x5b 0x1d0 0x440 0x0 0x0 0x0 0x1b 0x1d8 0x448 0x0 0x0 0x0 0x5b 0x1dc 0x44c 0x0 0x0 0x0 0x5b 0x1e0 0x450 0x0 0x0 0x0 0x5b 0x1e4 0x454 0x0 0x0 0x0 0x5b 0x1e8 0x458 0x0 0x0 0x0 0x5b 0x1ec 0x45c 0x0 0x0 0x0 0x5b 0x1f0 0x460 0x0 0x0 0x0 0x5b 0x1f4 0x464 0x0 0x0 0x0 0x5b>;
						linux,phandle = <0x57>;
						phandle = <0x57>;
					};
				};
			};

			iomuxc-gpr@30340000 {
				compatible = "fsl,imx7d-iomuxc-gpr", "syscon";
				reg = <0x30340000 0x10000>;
				linux,phandle = <0x1a>;
				phandle = <0x1a>;
			};

			mqs {
				compatible = "fsl,imx6sx-mqs";
				gpr = <0x1a>;
				status = "disabled";
			};

			ocotp-ctrl@30350000 {
				compatible = "fsl,imx7d-ocotp", "syscon";
				reg = <0x30350000 0x10000>;
				clocks = <0x1 0x1b5>;
				linux,phandle = <0x1c>;
				phandle = <0x1c>;
			};

			anatop@30360000 {
				compatible = "fsl,imx7d-anatop", "fsl,imx6q-anatop", "syscon", "simple-bus";
				reg = <0x30360000 0x10000>;
				interrupts = <0x0 0x31 0x4 0x0 0x33 0x4>;
				linux,phandle = <0x1b>;
				phandle = <0x1b>;

				regulator-vdd1p0d@210 {
					compatible = "fsl,anatop-regulator";
					regulator-name = "vdd1p0d";
					regulator-min-microvolt = <0xc3500>;
					regulator-max-microvolt = <0x124f80>;
					anatop-reg-offset = <0x210>;
					anatop-vol-bit-shift = <0x8>;
					anatop-vol-bit-width = <0x5>;
					anatop-min-bit-val = <0x8>;
					anatop-min-voltage = <0xc3500>;
					anatop-max-voltage = <0x124f80>;
					anatop-enable-bit = <0x0>;
					linux,phandle = <0x20>;
					phandle = <0x20>;
				};

				regulator-vdd1p2@220 {
					compatible = "fsl,anatop-regulator";
					regulator-name = "vdd1p2";
					regulator-min-microvolt = <0x10c8e0>;
					regulator-max-microvolt = <0x13d620>;
					anatop-reg-offset = <0x220>;
					anatop-vol-bit-shift = <0x8>;
					anatop-vol-bit-width = <0x5>;
					anatop-min-bit-val = <0x8>;
					anatop-min-voltage = <0x10c8e0>;
					anatop-max-voltage = <0x13d620>;
					anatop-enable-bit = <0x1f>;
					linux,phandle = <0x21>;
					phandle = <0x21>;
				};
			};

			tempmon {
				compatible = "fsl,imx7d-tempmon";
				interrupts = <0x0 0x31 0x4>;
				fsl,tempmon = <0x1b>;
				fsl,tempmon-data = <0x1c>;
				clocks = <0x1 0x6>;
			};

			caam-snvs@30370000 {
				compatible = "fsl,imx6q-caam-snvs";
				reg = <0x30370000 0x10000>;
			};

			snvs@30370000 {
				compatible = "fsl,sec-v4.0-mon", "syscon", "simple-mfd";
				reg = <0x30370000 0x10000>;
				linux,phandle = <0x1d>;
				phandle = <0x1d>;

				snvs-rtc-lp {
					compatible = "fsl,sec-v4.0-mon-rtc-lp";
					regmap = <0x1d>;
					offset = <0x34>;
					interrupts = <0x0 0x13 0x4 0x0 0x14 0x4>;
					status = "disabled";
				};

				snvs-powerkey {
					compatible = "fsl,sec-v4.0-pwrkey";
					regmap = <0x1d>;
					interrupts = <0x0 0x4 0x4>;
					linux,keycode = <0x74>;
					wakeup;
				};

				snvs-poweroff {
					compatible = "syscon-poweroff";
					regmap = <0x1d>;
					offset = <0x38>;
					mask = <0x61>;
				};
			};

			ccm@30380000 {
				compatible = "fsl,imx7d-ccm";
				reg = <0x30380000 0x10000>;
				interrupts = <0x0 0x55 0x4 0x0 0x56 0x4>;
				#clock-cells = <0x1>;
				clocks = <0x1e 0x1f>;
				clock-names = "ckil", "osc";
				assigned-clocks = <0x1 0x1ae>;
				assigned-clock-rates = <0x34bc0000>;
				linux,phandle = <0x1>;
				phandle = <0x1>;
			};

			src@30390000 {
				compatible = "fsl,imx7d-src", "fsl,imx51-src", "syscon";
				reg = <0x30390000 0x10000>;
				interrupts = <0x0 0x59 0x4>;
				#reset-cells = <0x1>;
				linux,phandle = <0x29>;
				phandle = <0x29>;
			};

			gpc@303a0000 {
				compatible = "fsl,imx7d-gpc";
				reg = <0x303a0000 0x10000>;
				interrupt-controller;
				interrupts = <0x0 0x57 0x4>;
				#interrupt-cells = <0x3>;
				interrupt-parent = <0x3>;
				fsl,mf-mix-wakeup-irq = <0x54010000 0xc00 0x0 0x1040640>;
				mipi-phy-supply = <0x20>;
				pcie-phy-supply = <0x20>;
				vcc-supply = <0x21>;
				linux,phandle = <0x13>;
				phandle = <0x13>;
			};
		};

		aips-bus@30400000 {
			compatible = "fsl,aips-bus", "simple-bus";
			#address-cells = <0x1>;
			#size-cells = <0x1>;
			reg = <0x30400000 0x400000>;
			ranges;

			adc@30610000 {
				compatible = "fsl,imx7d-adc";
				reg = <0x30610000 0x10000>;
				interrupts = <0x0 0x62 0x4>;
				clocks = <0x1 0x1b6>;
				num-channels = <0x4>;
				clock-names = "adc";
				status = "okay";
				vref-supply = <0x22>;
			};

			adc@30620000 {
				compatible = "fsl,imx7d-adc";
				reg = <0x30620000 0x10000>;
				interrupts = <0x0 0x63 0x4>;
				clocks = <0x1 0x1b6>;
				num-channels = <0x4>;
				clock-names = "adc";
				status = "okay";
				vref-supply = <0x22>;
			};

			ecspi@30630000 {
				#address-cells = <0x1>;
				#size-cells = <0x0>;
				compatible = "fsl,imx7d-ecspi", "fsl,imx6sx-ecspi", "fsl,imx51-ecspi";
				reg = <0x30630000 0x10000>;
				interrupts = <0x0 0x22 0x4>;
				clocks = <0x1 0x10a 0x1 0x10a>;
				clock-names = "ipg", "per";
				status = "disabled";
			};

			flextimer@30640000 {
				compatible = "fsl,imx7d-flextimer";
				reg = <0x30640000 0x10000>;
				interrupts = <0x0 0x11 0x4>;
				status = "disabled";
			};

			flextimer@30650000 {
				compatible = "fsl,imx7d-flextimer";
				reg = <0x30650000 0x10000>;
				interrupts = <0x0 0x12 0x4>;
				status = "disabled";
			};

			pwm@30660000 {
				compatible = "fsl,imx7d-pwm", "fsl,imx27-pwm";
				reg = <0x30660000 0x10000>;
				interrupts = <0x0 0x51 0x4>;
				clocks = <0x1 0x10e 0x1 0x10e>;
				clock-names = "ipg", "per";
				#pwm-cells = <0x2>;
				status = "disabled";
			};

			pwm@30670000 {
				compatible = "fsl,imx7d-pwm", "fsl,imx27-pwm";
				reg = <0x30670000 0x10000>;
				interrupts = <0x0 0x52 0x4>;
				clocks = <0x1 0x112 0x1 0x112>;
				clock-names = "ipg", "per";
				#pwm-cells = <0x2>;
				status = "okay";
				pinctrl-names = "default";
				pinctrl-0 = <0x23>;
				linux,phandle = <0x5f>;
				phandle = <0x5f>;
			};

			pwm@30680000 {
				compatible = "fsl,imx7d-pwm", "fsl,imx27-pwm";
				reg = <0x30680000 0x10000>;
				interrupts = <0x0 0x53 0x4>;
				clocks = <0x1 0x116 0x1 0x116>;
				clock-names = "ipg", "per";
				#pwm-cells = <0x2>;
				status = "disabled";
			};

			pwm@30690000 {
				compatible = "fsl,imx7d-pwm", "fsl,imx27-pwm";
				reg = <0x30690000 0x10000>;
				interrupts = <0x0 0x54 0x4>;
				clocks = <0x1 0x11a 0x1 0x11a>;
				clock-names = "ipg", "per";
				#pwm-cells = <0x2>;
				status = "disabled";
			};

			system-counter-rd@306a0000 {
				compatible = "fsl,imx7d-system-counter-rd";
				reg = <0x306a0000 0x10000>;
				status = "disabled";
			};

			system-counter-cmp@306b0000 {
				compatible = "fsl,imx7d-system-counter-cmp";
				reg = <0x306b0000 0x10000>;
				status = "disabled";
			};

			system-counter-ctrl@306c0000 {
				compatible = "fsl,imx7d-system-counter-ctrl";
				reg = <0x306c0000 0x10000>;
				interrupts = <0x0 0x2f 0x4 0x0 0x30 0x4>;
				status = "disabled";
			};

			pcie-phy@306d0000 {
				compatible = "fsl,imx-pcie-phy";
				reg = <0x306d0000 0x10000>;
				status = "okay";
			};

			epdc@306f0000 {
				compatible = "fsl,imx7d-epdc";
				interrupts = <0x0 0x75 0x4>;
				reg = <0x306f0000 0x10000>;
				clocks = <0x1 0x19d 0x1 0x7a>;
				clock-names = "epdc_axi", "epdc_pix";
				epdc-ram = <0x1a 0x4 0x1e>;
				status = "disabled";
			};

			epxp@30700000 {
				compatible = "fsl,imx7d-pxp-dma";
				interrupts = <0x0 0x8 0x4 0x0 0x2e 0x4>;
				reg = <0x30700000 0x10000>;
				clocks = <0x1 0x1b7 0x1 0x1b8>;
				clock-names = "pxp_ipg", "pxp_axi";
				status = "okay";
			};

			csi@30710000 {
				compatible = "fsl,imx7d-csi", "fsl,imx6s-csi";
				reg = <0x30710000 0x10000>;
				interrupts = <0x0 0x7 0x4>;
				clocks = <0x1 0x19d 0x1 0x146 0x1 0x19d>;
				clock-names = "disp-axi", "csi_mclk", "disp_dcic";
				status = "okay";
				csi-mux-mipi = <0x1a 0x14 0x4>;

				port {

					endpoint {
						remote-endpoint = <0x24>;
						linux,phandle = <0x2b>;
						phandle = <0x2b>;
					};
				};
			};

			lcdif@30730000 {
				compatible = "fsl,imx7d-lcdif", "fsl,imx28-lcdif";
				reg = <0x30730000 0x10000>;
				interrupts = <0x0 0x5 0x4>;
				clocks = <0x1 0x7e 0x1 0x19d 0x1 0x19d>;
				clock-names = "pix", "axi", "disp_axi";
				status = "okay";
				pinctrl-names = "default";
				pinctrl-0 = <0x25 0x26>;
				display = <0x27>;

				display0 {
					bits-per-pixel = <0x20>;
					bus-width = <0x18>;
					linux,phandle = <0x27>;
					phandle = <0x27>;

					display-timings {
						native-mode = <0x28>;

						timing0 {
							clock-frequency = <0x1be0b80>;
							hactive = <0x320>;
							vactive = <0x1e0>;
							hfront-porch = <0x28>;
							hback-porch = <0x28>;
							hsync-len = <0x30>;
							vback-porch = <0x1d>;
							vfront-porch = <0xd>;
							vsync-len = <0x3>;
							hsync-active = <0x0>;
							vsync-active = <0x0>;
							de-active = <0x1>;
							pixelclk-active = <0x0>;
							linux,phandle = <0x28>;
							phandle = <0x28>;
						};
					};
				};
			};

			mipi-csi@30750000 {
				compatible = "fsl,imx7d-mipi-csi";
				reg = <0x30750000 0x10000>;
				interrupts = <0x0 0x19 0x4>;
				clocks = <0x1 0x86 0x1 0x8a>;
				clock-names = "mipi_clk", "phy_clk";
				mipi-phy-supply = <0x20>;
				csis-phy-reset = <0x29 0x28 0x2>;
				bus-width = <0x4>;
				status = "okay";
				clock-frequency = <0xe4e1c00>;

				port {

					endpoint1 {
						remote-endpoint = <0x2a>;
						data-lanes = <0x2>;
						csis-hs-settle = <0xd>;
						csis-clk-settle = <0x2>;
						csis-wclk;
						linux,phandle = <0x3d>;
						phandle = <0x3d>;
					};

					endpoint2 {
						remote-endpoint = <0x2b>;
						linux,phandle = <0x24>;
						phandle = <0x24>;
					};
				};
			};

			mipi-dsi@30760000 {
				compatible = "fsl,imx7d-mipi-dsi";
				reg = <0x30760000 0x10000>;
				interrupts = <0x0 0x29 0x4>;
				clocks = <0x1 0x82 0x1 0x8a>;
				clock-names = "mipi_cfg_clk", "mipi_pllref_clk";
				mipi-phy-supply = <0x20>;
				status = "disabled";
			};

			ddrc@307a0000 {
				compatible = "fsl,imx7-ddrc";
				reg = <0x307a0000 0x10000>;
			};
		};

		aips-bus@30800000 {
			compatible = "fsl,aips-bus", "simple-bus";
			#address-cells = <0x1>;
			#size-cells = <0x1>;
			reg = <0x30800000 0x400000>;
			ranges;

			spba-bus@30800000 {
				compatible = "fsl,spba-bus", "simple-bus";
				#address-cells = <0x1>;
				#size-cells = <0x1>;
				reg = <0x30800000 0x100000>;
				ranges;

				ecspi@30820000 {
					#address-cells = <0x1>;
					#size-cells = <0x0>;
					compatible = "fsl,imx7d-ecspi", "fsl,imx6sx-ecspi", "fsl,imx51-ecspi";
					reg = <0x30820000 0x10000>;
					interrupts = <0x0 0x1f 0x4>;
					clocks = <0x1 0xfe 0x1 0xfe>;
					clock-names = "ipg", "per";
					dmas = <0x2c 0x0 0x7 0x1 0x2c 0x1 0x7 0x2>;
					dma-names = "rx", "tx";
					status = "okay";
					fsl,spi-num-chipselects = <0x1>;
					pinctrl-names = "default", "sleep";
					pinctrl-0 = <0x2d>;
					pinctrl-1 = <0x2e>;
					cs-gpios = <0x2f 0x13 0x0>;

					ads7846@0 {
						reg = <0x0>;
						compatible = "ti,ads7846";
						interrupt-parent = <0x30>;
						interrupts = <0x9 0x0>;
						spi-max-frequency = <0x16e360>;
						pendown-gpio = <0x30 0x9 0x0>;
						ti,x-min = [00 7d];
						ti,x-max = [0f a8];
						ti,y-min = [01 1a];
						ti,y-max = [0f 18];
						ti,x-plate-ohms = [00 b4];
						ti,pressure-max = [00 ff];
						ti,debounce-max = [00 0a];
						ti,debounce-tol = [00 03];
						ti,debounce-rep = [00 01];
						ti,settle-delay-usec = [00 96];
						ti,keep-vref-on;
						linux,wakeup;
					};
				};

				ecspi@30830000 {
					#address-cells = <0x1>;
					#size-cells = <0x0>;
					compatible = "fsl,imx7d-ecspi", "fsl,imx6sx-ecspi", "fsl,imx51-ecspi";
					reg = <0x30830000 0x10000>;
					interrupts = <0x0 0x20 0x4>;
					clocks = <0x1 0x102 0x1 0x102>;
					clock-names = "ipg", "per";
					dmas = <0x2c 0x2 0x7 0x1 0x2c 0x3 0x7 0x2>;
					dma-names = "rx", "tx";
					status = "okay";
					fsl,spi-num-chipselects = <0x1>;
					pinctrl-names = "default", "sleep";
					pinctrl-0 = <0x31>;
					cs-gpios = <0x2f 0x17 0x0>;

					spi@0 {
						compatible = "spidev";
						reg = <0x0>;
						spi-max-frequency = <0x337f980>;
					};
				};

				ecspi@30840000 {
					#address-cells = <0x1>;
					#size-cells = <0x0>;
					compatible = "fsl,imx7d-ecspi", "fsl,imx6sx-ecspi", "fsl,imx51-ecspi";
					reg = <0x30840000 0x10000>;
					interrupts = <0x0 0x21 0x4>;
					clocks = <0x1 0x106 0x1 0x106>;
					clock-names = "ipg", "per";
					dmas = <0x2c 0x4 0x7 0x1 0x2c 0x5 0x7 0x2>;
					dma-names = "rx", "tx";
					status = "disabled";
				};

				serial@30860000 {
					compatible = "fsl,imx7d-uart", "fsl,imx6q-uart", "fsl,imx21-uart";
					reg = <0x30860000 0x10000>;
					interrupts = <0x0 0x1a 0x4>;
					clocks = <0x1 0xe2 0x1 0xe2>;
					clock-names = "ipg", "per";
					dmas = <0x2c 0x16 0x4 0x0 0x2c 0x17 0x4 0x0>;
					dma-names = "rx", "tx";
					status = "okay";
					pinctrl-names = "default";
					pinctrl-0 = <0x32>;
					assigned-clocks = <0x1 0xe3>;
					assigned-clock-parents = <0x1 0x0>;
				};

				serial@30890000 {
					compatible = "fsl,imx7d-uart", "fsl,imx6q-uart", "fsl,imx21-uart";
					reg = <0x30890000 0x10000>;
					interrupts = <0x0 0x1b 0x4>;
					clocks = <0x1 0xe6 0x1 0xe6>;
					clock-names = "ipg", "per";
					dmas = <0x2c 0x18 0x4 0x0 0x2c 0x19 0x4 0x0>;
					dma-names = "rx", "tx";
					status = "okay";
					pinctrl-names = "default";
					pinctrl-0 = <0x33>;
					assigned-clocks = <0x1 0xe7>;
					assigned-clock-parents = <0x1 0xd>;
					fsl,uart-has-rtscts;
				};

				serial@30880000 {
					compatible = "fsl,imx7d-uart", "fsl,imx6q-uart", "fsl,imx21-uart";
					reg = <0x30880000 0x10000>;
					interrupts = <0x0 0x1c 0x4>;
					clocks = <0x1 0xea 0x1 0xea>;
					clock-names = "ipg", "per";
					dmas = <0x2c 0x1a 0x4 0x0 0x2c 0x1b 0x4 0x0>;
					dma-names = "rx", "tx";
					status = "okay";
					pinctrl-names = "default";
					pinctrl-0 = <0x34>;
					assigned-clocks = <0x1 0xeb>;
					assigned-clock-parents = <0x1 0xd>;
					fsl,uart-has-rtscts;
				};

				sai@308a0000 {
					compatible = "fsl,imx7d-sai", "fsl,imx6sx-sai";
					reg = <0x308a0000 0x10000>;
					interrupts = <0x0 0x5f 0x4>;
					clocks = <0x1 0x1aa 0x1 0x19d 0x1 0x8e 0x1 0x19d 0x1 0x19d>;
					clock-names = "bus", "mclk0", "mclk1", "mclk2", "mclk3";
					dma-names = "rx", "tx";
					dmas = <0x2c 0x8 0x18 0x0 0x2c 0x9 0x18 0x0>;
					status = "okay";
					#sound-dai-cells = <0x1>;
					pinctrl-names = "default";
					pinctrl-0 = <0x35 0x36>;
					assigned-clocks = <0x1 0x8f 0x1 0x8e>;
					assigned-clock-parents = <0x1 0x1ae>;
					assigned-clock-rates = <0x0 0x2328000>;
					linux,phandle = <0x61>;
					phandle = <0x61>;
				};

				sai@308b0000 {
					compatible = "fsl,imx7d-sai", "fsl,imx6sx-sai";
					reg = <0x308b0000 0x10000>;
					interrupts = <0x0 0x60 0x4>;
					clocks = <0x1 0x1ab 0x1 0x19d 0x1 0x92 0x1 0x19d 0x1 0x19d>;
					clock-names = "bus", "mclk0", "mclk1", "mclk2", "mclk3";
					dma-names = "rx", "tx";
					dmas = <0x2c 0xa 0x18 0x0 0x2c 0xb 0x18 0x0>;
					status = "okay";
					pinctrl-names = "default";
					pinctrl-0 = <0x37>;
					assigned-clocks = <0x1 0x93 0x1 0x92>;
					assigned-clock-parents = <0x1 0x1ae>;
					assigned-clock-rates = <0x0 0x2328000>;
				};

				sai@308c0000 {
					compatible = "fsl,imx7d-sai", "fsl,imx6sx-sai";
					reg = <0x308c0000 0x10000>;
					interrupts = <0x0 0x32 0x4>;
					clocks = <0x1 0x1ac 0x1 0x19d 0x1 0x96 0x1 0x19d 0x1 0x19d>;
					clock-names = "bus", "mclk0", "mclk1", "mclk2", "mclk3";
					dma-names = "rx", "tx";
					dmas = <0x2c 0xc 0x18 0x0 0x2c 0xd 0x18 0x0>;
					status = "disabled";
				};
			};

			caam@30900000 {
				compatible = "fsl,imx7d-caam", "fsl,sec-v4.0";
				#address-cells = <0x1>;
				#size-cells = <0x1>;
				reg = <0x30900000 0x40000>;
				ranges = <0x0 0x30900000 0x40000>;
				interrupts = <0x0 0x5b 0x4>;
				clocks = <0x1 0x1b4 0x1 0x5a>;
				clock-names = "caam_ipg", "caam_aclk";

				jr0@1000 {
					compatible = "fsl,sec-v4.0-job-ring";
					reg = <0x1000 0x1000>;
					interrupts = <0x0 0x69 0x4>;
				};

				jr1@2000 {
					compatible = "fsl,sec-v4.0-job-ring";
					reg = <0x2000 0x1000>;
					interrupts = <0x0 0x6a 0x4>;
				};

				jr2@3000 {
					compatible = "fsl,sec-v4.0-job-ring";
					reg = <0x3000 0x1000>;
					interrupts = <0x0 0x72 0x4>;
				};
			};

			can@30a00000 {
				compatible = "fsl,imx7d-flexcan", "fsl,imx6q-flexcan";
				reg = <0x30a00000 0x10000>;
				interrupts = <0x0 0x6e 0x4>;
				clocks = <0x1 0x19d 0x1 0xca>;
				clock-names = "ipg", "per";
				stop-mode = <0x1a 0x10 0x1 0x10 0x11>;
				status = "disabled";
			};

			can@30a10000 {
				compatible = "fsl,imx7d-flexcan", "fsl,imx6q-flexcan";
				reg = <0x30a10000 0x10000>;
				interrupts = <0x0 0x6f 0x4>;
				clocks = <0x1 0x19d 0x1 0xce>;
				clock-names = "ipg", "per";
				stop-mode = <0x1a 0x10 0x2 0x10 0x12>;
				status = "okay";
				pinctrl-names = "default";
				pinctrl-0 = <0x38>;
				xceiver-supply = <0x39>;
			};

			i2c@30a20000 {
				#address-cells = <0x1>;
				#size-cells = <0x0>;
				compatible = "fsl,imx7d-i2c", "fsl,imx21-i2c";
				reg = <0x30a20000 0x10000>;
				interrupts = <0x0 0x23 0x4>;
				clocks = <0x1 0xd2>;
				status = "okay";
				clock-frequency = <0x186a0>;
				pinctrl-names = "default";
				pinctrl-0 = <0x3a>;

				pfuze3000@08 {
					compatible = "fsl,pfuze3000";
					reg = <0x8>;

					regulators {

						sw1a {
							regulator-min-microvolt = <0xaae60>;
							regulator-max-microvolt = <0x325aa0>;
							regulator-boot-on;
							regulator-always-on;
							regulator-ramp-delay = <0x186a>;
							linux,phandle = <0x2>;
							phandle = <0x2>;
						};

						sw1b {
							regulator-min-microvolt = <0xaae60>;
							regulator-max-microvolt = <0x1681b8>;
							regulator-boot-on;
							regulator-always-on;
							regulator-ramp-delay = <0x186a>;
						};

						sw2 {
							regulator-min-microvolt = <0x16e360>;
							regulator-max-microvolt = <0x1c3a90>;
							regulator-boot-on;
							regulator-always-on;
						};

						sw3 {
							regulator-min-microvolt = <0xdbba0>;
							regulator-max-microvolt = <0x192d50>;
							regulator-boot-on;
							regulator-always-on;
						};

						swbst {
							regulator-min-microvolt = <0x4c4b40>;
							regulator-max-microvolt = <0x4e9530>;
						};

						vsnvs {
							regulator-min-microvolt = <0xf4240>;
							regulator-max-microvolt = <0x2dc6c0>;
							regulator-boot-on;
							regulator-always-on;
						};

						vrefddr {
							regulator-boot-on;
							regulator-always-on;
						};

						vldo1 {
							regulator-min-microvolt = <0x1b7740>;
							regulator-max-microvolt = <0x325aa0>;
							regulator-always-on;
						};

						vldo2 {
							status = "disabled";
						};

						vccsd {
							regulator-min-microvolt = <0x2b7cd0>;
							regulator-max-microvolt = <0x325aa0>;
							regulator-boot-on;
							linux,phandle = <0x58>;
							phandle = <0x58>;

							regulator-state-mem {
								regulator-off-in-suspend;
							};
						};

						v33 {
							regulator-min-microvolt = <0x2b7cd0>;
							regulator-max-microvolt = <0x2b7cd0>;
							regulator-always-on;
						};

						vldo3 {
							regulator-min-microvolt = <0x1b7740>;
							regulator-max-microvolt = <0x325aa0>;
							regulator-always-on;
						};

						vldo4 {
							regulator-min-microvolt = <0x1b7740>;
							regulator-max-microvolt = <0x325aa0>;
							regulator-always-on;
							linux,phandle = <0x3c>;
							phandle = <0x3c>;
						};
					};
				};
			};

			i2c@30a30000 {
				#address-cells = <0x1>;
				#size-cells = <0x0>;
				compatible = "fsl,imx7d-i2c", "fsl,imx21-i2c";
				reg = <0x30a30000 0x10000>;
				interrupts = <0x0 0x24 0x4>;
				clocks = <0x1 0xd6>;
				status = "okay";
				clock-frequency = <0x186a0>;
				pinctrl-names = "default";
				pinctrl-0 = <0x3b>;

				wm8731@1a {
					#sound-dai-cells = <0x0>;
					compatible = "wlf,wm8731";
					reg = <0x1a>;
					clocks = <0x1 0x14a>;
					clock-names = "mclk";
					status = "okay";
					linux,phandle = <0x62>;
					phandle = <0x62>;
				};

				rtc@0x68 {
					compatible = "dallas,ds1307";
					reg = <0x68>;
				};

				ov5640_mipi@3c {
					compatible = "ovti,ov5640_mipi";
					reg = <0x3c>;
					clocks = <0x1 0x19d>;
					clock-names = "csi_mclk";
					csi_id = <0x0>;
					pwn-gpios = <0x2f 0x9 0x1>;
					rst-gpios = <0x2f 0xa 0x0>;
					AVDD-supply = <0x3c>;
					mclk = <0x16e3600>;
					mclk_source = <0x0>;

					port {

						endpoint {
							remote-endpoint = <0x3d>;
							linux,phandle = <0x2a>;
							phandle = <0x2a>;
						};
					};
				};
			};

			i2c@30a40000 {
				#address-cells = <0x1>;
				#size-cells = <0x0>;
				compatible = "fsl,imx7d-i2c", "fsl,imx21-i2c";
				reg = <0x30a40000 0x10000>;
				interrupts = <0x0 0x25 0x4>;
				clocks = <0x1 0xda>;
				status = "disabled";
			};

			i2c@30a50000 {
				#address-cells = <0x1>;
				#size-cells = <0x0>;
				compatible = "fsl,imx7d-i2c", "fsl,imx21-i2c";
				reg = <0x30a50000 0x10000>;
				interrupts = <0x0 0x26 0x4>;
				clocks = <0x1 0xde>;
				status = "okay";
				clock-frequency = <0x186a0>;
				pinctrl-names = "default";
				pinctrl-0 = <0x3e>;

				ft5x06_ts@38 {
					compatible = "edt,edt-ft5x06";
					reg = <0x38>;
					interrupt-parent = <0x3f>;
					interrupts = <0x1e 0x0>;
					touchscreen-size-x = <0x320>;
					touchscreen-size-y = <0x1e0>;
					touchscreen-inverted-x;
					touchscreen-inverted-y;
				};
			};

			serial@30a60000 {
				compatible = "fsl,imx7d-uart", "fsl,imx6q-uart", "fsl,imx21-uart";
				reg = <0x30a60000 0x10000>;
				interrupts = <0x0 0x1d 0x4>;
				clocks = <0x1 0xee 0x1 0xee>;
				clock-names = "ipg", "per";
				dmas = <0x2c 0x1c 0x4 0x0 0x2c 0x1d 0x4 0x0>;
				dma-names = "rx", "tx";
				status = "disabled";
			};

			serial@30a70000 {
				compatible = "fsl,imx7d-uart", "fsl,imx6q-uart", "fsl,imx21-uart";
				reg = <0x30a70000 0x10000>;
				interrupts = <0x0 0x1e 0x4>;
				clocks = <0x1 0xf2 0x1 0xf2>;
				clock-names = "ipg", "per";
				dmas = <0x2c 0x1e 0x4 0x0 0x2c 0x1f 0x4 0x0>;
				dma-names = "rx", "tx";
				status = "disabled";
			};

			serial@30a80000 {
				compatible = "fsl,imx7d-uart", "fsl,imx6q-uart", "fsl,imx21-uart";
				reg = <0x30a80000 0x10000>;
				interrupts = <0x0 0x10 0x4>;
				clocks = <0x1 0xf6 0x1 0xf6>;
				clock-names = "ipg", "per";
				dmas = <0x2c 0x20 0x4 0x0 0x2c 0x21 0x4 0x0>;
				dma-names = "rx", "tx";
				status = "disabled";
			};

			serial@30a90000 {
				compatible = "fsl,imx7d-uart", "fsl,imx6q-uart", "fsl,imx21-uart";
				reg = <0x30a90000 0x10000>;
				interrupts = <0x0 0x7e 0x4>;
				clocks = <0x1 0xfa 0x1 0xfa>;
				clock-names = "ipg", "per";
				dmas = <0x2c 0x22 0x4 0x0 0x2c 0x23 0x4 0x0>;
				dma-names = "rx", "tx";
				status = "disabled";
			};

			mu@30aa0000 {
				compatible = "fsl,imx7d-mu", "fsl,imx6sx-mu";
				reg = <0x30aa0000 0x10000>;
				interrupts = <0x0 0x58 0x4>;
				clocks = <0x1 0x1b1>;
				clock-names = "mu";
				status = "okay";
			};

			rpmsg {
				compatible = "fsl,imx7d-rpmsg";
				status = "disabled";
			};

			sema4@30ac0000 {
				compatible = "fsl,imx7d-sema4";
				reg = <0x30ac0000 0x10000>;
				interrupts = <0x0 0x74 0x4>;
				clocks = <0x1 0x1b2>;
				clock-names = "sema4";
				status = "okay";
			};

			usb@30b10000 {
				compatible = "fsl,imx7d-usb", "fsl,imx27-usb";
				reg = <0x30b10000 0x200>;
				interrupts = <0x0 0x2b 0x4>;
				clocks = <0x1 0x1a6>;
				fsl,usbphy = <0x40>;
				fsl,usbmisc = <0x41 0x0>;
				phy-clkgate-delay-us = <0x190>;
				status = "okay";
				vbus-supply = <0x42>;
				dr_mode = "host";
			};

			usb@30b20000 {
				compatible = "fsl,imx7d-usb", "fsl,imx27-usb";
				reg = <0x30b20000 0x200>;
				interrupts = <0x0 0x2a 0x4>;
				clocks = <0x1 0x1a6>;
				fsl,usbphy = <0x43>;
				fsl,usbmisc = <0x44 0x0>;
				phy-clkgate-delay-us = <0x190>;
				status = "okay";
				vbus-supply = <0x45>;
				dr_mode = "host";
			};

			usb@30b30000 {
				compatible = "fsl,imx7d-usb", "fsl,imx27-usb";
				reg = <0x30b30000 0x200>;
				interrupts = <0x0 0x28 0x4>;
				clocks = <0x1 0x1a6>;
				fsl,usbphy = <0x46>;
				fsl,usbmisc = <0x47 0x0>;
				phy_type = "hsic";
				dr_mode = "host";
				phy-clkgate-delay-us = <0x190>;
				status = "okay";
				vbus-supply = <0x48>;
			};

			usbmisc@30b10200 {
				#index-cells = <0x1>;
				compatible = "fsl,imx7d-usbmisc", "fsl,imx6q-usbmisc";
				reg = <0x30b10200 0x200>;
				linux,phandle = <0x41>;
				phandle = <0x41>;
			};

			usbmisc@30b20200 {
				#index-cells = <0x1>;
				compatible = "fsl,imx7d-usbmisc", "fsl,imx6q-usbmisc";
				reg = <0x30b20200 0x200>;
				linux,phandle = <0x44>;
				phandle = <0x44>;
			};

			usbmisc@30b30200 {
				#index-cells = <0x1>;
				compatible = "fsl,imx7d-usbmisc", "fsl,imx6q-usbmisc";
				reg = <0x30b30200 0x200>;
				linux,phandle = <0x47>;
				phandle = <0x47>;
			};

			usbphy_nop1 {
				compatible = "usb-nop-xceiv";
				clocks = <0x1 0x1a7>;
				clock-names = "main_clk";
				linux,phandle = <0x40>;
				phandle = <0x40>;
			};

			usbphy_nop2 {
				compatible = "usb-nop-xceiv";
				clocks = <0x1 0x1a8>;
				clock-names = "main_clk";
				linux,phandle = <0x43>;
				phandle = <0x43>;
			};

			usbphy_nop3 {
				compatible = "usb-nop-xceiv";
				clocks = <0x1 0x6e>;
				clock-names = "main_clk";
				vcc-supply = <0x21>;
				linux,phandle = <0x46>;
				phandle = <0x46>;
			};

			usdhc@30b40000 {
				compatible = "fsl,imx7d-usdhc", "fsl,imx6sl-usdhc";
				reg = <0x30b40000 0x10000>;
				interrupts = <0x0 0x16 0x4>;
				clocks = <0x1 0x1a9 0x1 0x56 0x1 0xbe>;
				clock-names = "ipg", "ahb", "per";
				fsl,tuning-start-tap = <0x14>;
				fsl,tuning-step = <0x2>;
				bus-width = <0x4>;
				status = "okay";
				pinctrl-names = "default", "state_100mhz", "state_200mhz";
				pinctrl-0 = <0x49 0x4a>;
				pinctrl-1 = <0x4b 0x4a>;
				pinctrl-2 = <0x4c 0x4a>;
				cd-gpios = <0x4d 0x0 0x1>;
				no-1-8-v;
				enable-sdio-wakeup;
				keep-power-in-suspend;
			};

			usdhc@30b50000 {
				compatible = "fsl,imx7d-usdhc", "fsl,imx6sx-usdhc";
				reg = <0x30b50000 0x10000>;
				interrupts = <0x0 0x17 0x4>;
				clocks = <0x1 0x1a9 0x1 0x56 0x1 0xc2>;
				clock-names = "ipg", "ahb", "per";
				fsl,tuning-start-tap = <0x14>;
				fsl,tuning-step = <0x2>;
				bus-width = <0x4>;
				status = "okay";
				pinctrl-names = "default", "state_100mhz", "state_200mhz", "sleep";
				pinctrl-0 = <0x4e 0x4f>;
				pinctrl-1 = <0x50 0x4f>;
				pinctrl-2 = <0x51 0x4f>;
				pinctrl-3 = <0x52 0x53>;
				enable-sdio-wakeup;
				keep-power-in-suspend;
				non-removable;
				pm-ignore-notify;
				wifi-host;
				vmmc-supply = <0x54>;
			};

			usdhc@30b60000 {
				compatible = "fsl,imx7d-usdhc", "fsl,imx6sx-usdhc";
				reg = <0x30b60000 0x10000>;
				interrupts = <0x0 0x18 0x4>;
				clocks = <0x1 0x1a9 0x1 0x56 0x1 0xc6>;
				clock-names = "ipg", "ahb", "per";
				fsl,tuning-start-tap = <0x14>;
				fsl,tuning-step = <0x2>;
				bus-width = <0x8>;
				status = "okay";
				pinctrl-names = "default", "state_100mhz", "state_200mhz";
				pinctrl-0 = <0x55>;
				pinctrl-1 = <0x56>;
				pinctrl-2 = <0x57>;
				vmmc-supply = <0x58>;
				assigned-clocks = <0x1 0xc6>;
				assigned-clock-rates = <0x17d78400>;
				no-1-8-v;
				non-removable;
			};

			sim@30b90000 {
				compatible = "fsl,imx7d-sim";
				reg = <0x30b90000 0x10000>;
				interrupts = <0x0 0x5a 0x4>;
				clocks = <0x1 0x126>;
				clock-names = "sim";
				status = "disabled";
			};

			sim@30ba0000 {
				compatible = "fsl,imx7d-sim";
				reg = <0x30ba0000 0x10000>;
				interrupts = <0x0 0x6 0x4>;
				status = "disabled";
			};

			qspi@30bb0000 {
				#address-cells = <0x1>;
				#size-cells = <0x0>;
				compatible = "fsl,imx7d-qspi";
				reg = <0x30bb0000 0x10000 0x60000000 0x10000000>;
				reg-names = "QuadSPI", "QuadSPI-memory";
				interrupts = <0x0 0x6b 0x4>;
				clocks = <0x1 0xba 0x1 0xba>;
				clock-names = "qspi_en", "qspi";
				status = "disabled";
			};

			weim@30bc0000 {
				compatible = "fsl,imx7d-weim", "fsl,imx6sx-weim", "fsl,imx6q-weim";
				reg = <0x30bc0000 0x10000>;
				interrupts = <0x0 0xd 0x4>;
				clocks = <0x1 0xb2>;
				status = "disabled";
			};

			sdma@30bd0000 {
				compatible = "fsl,imx7d-sdma", "fsl,imx35-sdma";
				reg = <0x30bd0000 0x10000>;
				interrupts = <0x0 0x2 0x4>;
				clocks = <0x1 0x1a4 0x1 0x5a>;
				clock-names = "ipg", "ahb";
				#dma-cells = <0x3>;
				iram = <0x59>;
				fsl,sdma-ram-script-name = "imx/sdma/sdma-imx7d.bin";
				status = "okay";
				linux,phandle = <0x2c>;
				phandle = <0x2c>;
			};

			ethernet@30be0000 {
				compatible = "fsl,imx7d-fec", "fsl,imx6sx-fec";
				reg = <0x30be0000 0x10000>;
				interrupts = <0x0 0x76 0x4 0x0 0x77 0x4 0x0 0x78 0x4>;
				clocks = <0x1 0x52 0x1 0x52 0x1 0xa2 0x1 0x2a 0x1 0xae>;
				clock-names = "ipg", "ahb", "ptp", "enet_clk_ref", "enet_out";
				stop-mode = <0x1a 0x10 0x3>;
				fsl,num-tx-queues = <0x3>;
				fsl,num-rx-queues = <0x3>;
				fsl,wakeup_irq = <0x2>;
				status = "okay";
				pinctrl-names = "default";
				pinctrl-0 = <0x5a>;
				phy-supply = <0x58>;
				assigned-clocks = <0x1 0xa3 0x1 0xa2>;
				assigned-clock-parents = <0x1 0x2b>;
				assigned-clock-rates = <0x0 0x5f5e100>;
				phy-mode = "rgmii";
				phy-handle = <0x5b>;
				fsl,magic-packet;

				mdio {
					#address-cells = <0x1>;
					#size-cells = <0x0>;

					ethernet-phy@0 {
						compatible = "ethernet-phy-ieee802.3-c22";
						reg = <0x0>;
						linux,phandle = <0x5b>;
						phandle = <0x5b>;
					};

					ethernet-phy@1 {
						compatible = "ethernet-phy-ieee802.3-c22";
						reg = <0x1>;
						linux,phandle = <0x5d>;
						phandle = <0x5d>;
					};
				};
			};

			ethernet@30bf0000 {
				compatible = "fsl,imx7d-fec", "fsl,imx6sx-fec";
				reg = <0x30bf0000 0x10000>;
				interrupts = <0x0 0x64 0x4 0x0 0x65 0x4 0x0 0x66 0x4>;
				clocks = <0x1 0x52 0x1 0x52 0x1 0xaa 0x1 0x2a 0x1 0xae>;
				clock-names = "ipg", "ahb", "ptp", "enet_clk_ref", "enet_out";
				stop-mode = <0x1a 0x10 0x4>;
				fsl,num-tx-queues = <0x3>;
				fsl,num-rx-queues = <0x3>;
				fsl,wakeup_irq = <0x2>;
				status = "okay";
				pinctrl-names = "default";
				pinctrl-0 = <0x5c>;
				phy-supply = <0x58>;
				assigned-clocks = <0x1 0xab 0x1 0xaa>;
				assigned-clock-parents = <0x1 0x2b>;
				assigned-clock-rates = <0x0 0x5f5e100>;
				phy-mode = "rgmii";
				phy-handle = <0x5d>;
				phy-reset-gpios = <0x2f 0x3 0x1>;
				fsl,magic-packet;
			};
		};

		pcie@0x33800000 {
			compatible = "fsl,imx7d-pcie", "snps,dw-pcie";
			reg = <0x33800000 0x4000 0x4ff00000 0x80000>;
			reg-names = "dbi", "config";
			#address-cells = <0x3>;
			#size-cells = <0x2>;
			device_type = "pci";
			ranges = <0x81000000 0x0 0x0 0x4ff80000 0x0 0x10000 0x82000000 0x0 0x40000000 0x40000000 0x0 0xff00000>;
			num-lanes = <0x1>;
			interrupts = <0x0 0x7a 0x4>;
			interrupt-names = "msi";
			#interrupt-cells = <0x1>;
			interrupt-map-mask = <0x0 0x0 0x0 0x7>;
			interrupt-map = <0x0 0x0 0x0 0x1 0x3 0x0 0x7d 0x4 0x0 0x0 0x0 0x2 0x3 0x0 0x7c 0x4 0x0 0x0 0x0 0x3 0x3 0x0 0x7b 0x4 0x0 0x0 0x0 0x4 0x3 0x0 0x7a 0x4>;
			clocks = <0x1 0x72 0x1 0x2b 0x1 0x76>;
			clock-names = "pcie", "pcie_bus", "pcie_phy";
			pcie-phy-supply = <0x20>;
			status = "okay";
			pinctrl-names = "default";
			pinctrl-0 = <0x5e>;
			reset-gpio = <0x3f 0x1f 0x1>;
		};
	};

	backlight {
		compatible = "pwm-backlight";
		pwms = <0x5f 0x0 0x4c4b40>;
		brightness-levels = <0x0 0x4 0x8 0x10 0x20 0x40 0x80 0xff>;
		default-brightness-level = <0x7>;
		status = "okay";
	};

	pxp_v4l2_out {
		compatible = "fsl,imx7d-pxp-v4l2", "fsl,imx6sx-pxp-v4l2", "fsl,imx6sl-pxp-v4l2";
		status = "okay";
	};

	sound {
		compatible = "simple-audio-card";
		simple-audio-card,name = "wm8731audio";
		simple-audio-card,widgets = "Headphone", "Headphone Jack", "Line", "Line Out", "Microphone", "Mic Jack", "Line", "Line In";
		simple-audio-card,routing = "Headphone Jack", "RHPOUT", "Headphone Jack", "LHPOUT", "LLINEIN", "Line Jack", "RLINEIN", "Line Jack", "MICIN", "Mic Bias", "Mic Bias", "Mic Jack";
		simple-audio-card,format = "i2s";
		simple-audio-card,bitclock-master = <0x60>;
		simple-audio-card,frame-master = <0x60>;
		assigned-clocks = <0x1 0x14b 0x1 0x14a>;
		assigned-clock-parents = <0x1 0x1ae>;
		assigned-clock-rates = <0x0 0xbb8000>;

		simple-audio-card,cpu {
			sound-dai = <0x61 0x0>;
			system-clock-direction = "out";
			linux,phandle = <0x60>;
			phandle = <0x60>;
		};

		simple-audio-card,codec {
			sound-dai = <0x62>;
			system-clock-type = "mclk";
			system-clock-frequency = <0xbb8000>;
			system-clock-direction = "in";
		};
	};

	gpio-keys {
		compatible = "gpio-keys";
		pinctrl-names = "default";
		pinctrl-0 = <0x63>;

		menu {
			label = "Menu";
			gpios = <0x3f 0x1c 0x1>;
			linux,code = <0x8b>;
		};

		home {
			label = "Home";
			gpios = <0x3f 0x1d 0x1>;
			linux,code = <0x66>;
		};

		back {
			label = "Back";
			gpios = <0x30 0xb 0x1>;
			linux,code = <0x9e>;
		};
	};

	regulators {
		compatible = "simple-bus";
		#address-cells = <0x1>;
		#size-cells = <0x0>;

		regulator@0 {
			compatible = "regulator-fixed";
			reg = <0x0>;
			regulator-name = "usb_otg1_vbus";
			regulator-min-microvolt = <0x4c4b40>;
			regulator-max-microvolt = <0x4c4b40>;
			gpio = <0x30 0x5 0x0>;
			enable-active-high;
			linux,phandle = <0x42>;
			phandle = <0x42>;
		};

		regulator@1 {
			compatible = "regulator-fixed";
			reg = <0x1>;
			regulator-name = "usb_otg2_vbus";
			regulator-min-microvolt = <0x4c4b40>;
			regulator-max-microvolt = <0x4c4b40>;
			gpio = <0x30 0x7 0x0>;
			enable-active-high;
			linux,phandle = <0x45>;
			phandle = <0x45>;
		};

		regulator@3 {
			compatible = "regulator-fixed";
			regulator-name = "VDD_SD1";
			regulator-min-microvolt = <0x325aa0>;
			regulator-max-microvolt = <0x325aa0>;
			gpio = <0x4d 0x2 0x0>;
			startup-delay-us = <0x30d40>;
			enable-active-high;
		};

		regulator@4 {
			compatible = "regulator-fixed";
			reg = <0x4>;
			regulator-name = "can2-3v3";
			regulator-min-microvolt = <0x325aa0>;
			regulator-max-microvolt = <0x325aa0>;
			gpio = <0x3f 0xe 0x1>;
			linux,phandle = <0x39>;
			phandle = <0x39>;
		};

		regulator@5 {
			compatible = "regulator-fixed";
			reg = <0x5>;
			regulator-name = "vref-1v8";
			regulator-min-microvolt = <0x1b7740>;
			regulator-max-microvolt = <0x1b7740>;
			linux,phandle = <0x22>;
			phandle = <0x22>;
		};

		fixedregulator@100 {
			compatible = "regulator-fixed";
			regulator-min-microvolt = <0x325aa0>;
			regulator-max-microvolt = <0x325aa0>;
			regulator-name = "wlreg_on";
			gpio = <0x30 0x4 0x0>;
			startup-delay-us = <0x64>;
			enable-active-high;
			linux,phandle = <0x54>;
			phandle = <0x54>;
		};

		reg_touch_3v3 {
			compatible = "regulator-fixed";
			regulator-name = "touch_3v3_supply";
			regulator-always-on;
			status = "okay";
		};

		reg_hsic_hub_pwr_on {
			compatible = "regulator-fixed";
			regulator-name = "hsic_hub_pwr_on";
			gpio = <0x30 0xa 0x0>;
			enable-active-high;
			regulator-always-on;
			status = "okay";
			linux,phandle = <0x48>;
			phandle = <0x48>;
		};

		reg_hsic_hub_connect {
			compatible = "regulator-fixed";
			regulator-name = "reg_hsic_hub_connect";
			gpio = <0x30 0xc 0x0>;
			enable-active-high;
			regulator-always-on;
			status = "okay";
		};
	};
};

