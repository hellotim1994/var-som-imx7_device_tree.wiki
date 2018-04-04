/*
 * Copyright (C) 2015 Freescale Semiconductor, Inc.
 * Copyright (C) 2016-2017 Variscite Ltd.
 *
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License version 2 as
 * published by the Free Software Foundation.
 */
/dts-v1/;

#include "imx7d.dtsi"
#include "imx7d-var-som.dtsi"

/ {
	model = "Variscite i.MX7 DUAL Smart Device Board";
	compatible = "fsl,imx7d-var-som", "fsl,imx7d";
};

&iomuxc {
	imx7d-sdb {
		pinctrl_usdhc3: usdhc3grp {
			fsl,pins = <
				MX7D_PAD_SD3_CMD__SD3_CMD		0x59
				MX7D_PAD_SD3_CLK__SD3_CLK		0x19
				MX7D_PAD_SD3_DATA0__SD3_DATA0		0x59
				MX7D_PAD_SD3_DATA1__SD3_DATA1		0x59
				MX7D_PAD_SD3_DATA2__SD3_DATA2		0x59
				MX7D_PAD_SD3_DATA3__SD3_DATA3		0x59
				MX7D_PAD_SD3_DATA4__SD3_DATA4		0x59
				MX7D_PAD_SD3_DATA5__SD3_DATA5		0x59
				MX7D_PAD_SD3_DATA6__SD3_DATA6		0x59
				MX7D_PAD_SD3_DATA7__SD3_DATA7		0x59
			>;
		};

		pinctrl_usdhc3_100mhz: usdhc3grp_100mhz {
			fsl,pins = <
				MX7D_PAD_SD3_CMD__SD3_CMD		0x5a
				MX7D_PAD_SD3_CLK__SD3_CLK		0x1a
				MX7D_PAD_SD3_DATA0__SD3_DATA0		0x5a
				MX7D_PAD_SD3_DATA1__SD3_DATA1		0x5a
				MX7D_PAD_SD3_DATA2__SD3_DATA2		0x5a
				MX7D_PAD_SD3_DATA3__SD3_DATA3		0x5a
				MX7D_PAD_SD3_DATA4__SD3_DATA4		0x5a
				MX7D_PAD_SD3_DATA5__SD3_DATA5		0x5a
				MX7D_PAD_SD3_DATA6__SD3_DATA6		0x5a
				MX7D_PAD_SD3_DATA7__SD3_DATA7		0x5a
			>;
		};

		pinctrl_usdhc3_200mhz: usdhc3grp_200mhz {
			fsl,pins = <
				MX7D_PAD_SD3_CMD__SD3_CMD		0x5b
				MX7D_PAD_SD3_CLK__SD3_CLK		0x1b
				MX7D_PAD_SD3_DATA0__SD3_DATA0		0x5b
				MX7D_PAD_SD3_DATA1__SD3_DATA1		0x5b
				MX7D_PAD_SD3_DATA2__SD3_DATA2		0x5b
				MX7D_PAD_SD3_DATA3__SD3_DATA3		0x5b
				MX7D_PAD_SD3_DATA4__SD3_DATA4		0x5b
				MX7D_PAD_SD3_DATA5__SD3_DATA5		0x5b
				MX7D_PAD_SD3_DATA6__SD3_DATA6		0x5b
				MX7D_PAD_SD3_DATA7__SD3_DATA7		0x5b
			>;
		};
			      
		pinctrl_uart2: uart2grp {
 		     	fsl,pins = <			        
				MX7D_PAD_LCD_CLK__UART2_DCE_RX 		0x79
				MX7D_PAD_LCD_ENABLE__UART2_DCE_TX	0x79
				MX7D_PAD_LCD_HSYNC__UART2_DCE_RTS	0x79
				MX7D_PAD_LCD_VSYNC__UART2_DCE_CTS	0x79
 			>;
 		};

	      	pinctrl_uart3: uart3grp {
 		     	fsl,pins = <			        
				MX7D_PAD_UART3_RTS_B__UART3_DCE_RTS	0x79
				MX7D_PAD_UART3_CTS_B__UART3_DCE_CTS	0x79
				MX7D_PAD_UART3_TX_DATA__UART3_DCE_TX	0x79
				MX7D_PAD_UART3_RX_DATA__UART3_DCE_RX	0x79
 			>;
 		};

		pinctrl_uart4: uart4grp {
 		     	fsl,pins = <			        
				MX7D_PAD_SAI2_TX_SYNC__UART4_DCE_RX	0x79
				MX7D_PAD_SAI2_TX_BCLK__UART4_DCE_TX	0x79
				MX7D_PAD_SAI2_RX_DATA__UART4_DCE_CTS	0x79
				MX7D_PAD_SAI2_TX_DATA__UART4_DCE_RTS	0x79
 			>;
 		};

		pinctrl_uart6: uart6grp {
 		     	fsl,pins = <			        
				MX7D_PAD_EPDC_DATA10__UART6_DCE_RTS	0x79
				MX7D_PAD_EPDC_DATA11__UART6_DCE_CTS	0x79
				MX7D_PAD_EPDC_DATA08__UART6_DCE_RX	0x79
				MX7D_PAD_EPDC_DATA09__UART6_DCE_TX	0x79
 			>;
 		};

		pinctrl_uart7: uart7grp {
 		     	fsl,pins = <			        
				MX7D_PAD_ECSPI2_MOSI__UART7_DCE_TX	0x79
				MX7D_PAD_ECSPI2_SCLK__UART7_DCE_RX	0x79
				MX7D_PAD_ECSPI2_SS0__UART7_DCE_CTS	0x79
				MX7D_PAD_ECSPI2_MISO__UART7_DCE_RTS	0x79
 			>;
 		};
	};



};

&usdhc3 {
	pinctrl-names = "default", "state_100mhz", "state_200mhz";
	pinctrl-0 = <&pinctrl_usdhc3>;
	pinctrl-1 = <&pinctrl_usdhc3_100mhz>;
	pinctrl-2 = <&pinctrl_usdhc3_200mhz>;
	vmmc-supply = <&vgen3_reg>;
	assigned-clocks = <&clks IMX7D_USDHC3_ROOT_CLK>;
	assigned-clock-rates = <400000000>;
	no-1-8-v;
	bus-width = <8>;
	non-removable;
	status = "okay";
};

&uart2 {
 	pinctrl-names = "default";
 	pinctrl-0 = <&pinctrl_uart2>;
	assigned-clocks = <&clks IMX7D_UART2_ROOT_SRC>;
 	assigned-clock-parents = <&clks IMX7D_PLL_SYS_MAIN_240M_CLK>;
 	/* fsl,uart-has-rtscts; */
	status = "okay";
};

&uart3 {
 	pinctrl-names = "default";
 	pinctrl-0 = <&pinctrl_uart3>;
	assigned-clocks = <&clks IMX7D_UART3_ROOT_SRC>;
 	assigned-clock-parents = <&clks IMX7D_PLL_SYS_MAIN_240M_CLK>;
 	/* fsl,uart-has-rtscts; */
	status = "okay";
};

&uart4 {
 	pinctrl-names = "default";
 	pinctrl-0 = <&pinctrl_uart4>;
	assigned-clocks = <&clks IMX7D_UART4_ROOT_SRC>;
 	assigned-clock-parents = <&clks IMX7D_PLL_SYS_MAIN_240M_CLK>;
 	/* fsl,uart-has-rtscts; */
	status = "okay";
};

&uart6 {
 	pinctrl-names = "default";
 	pinctrl-0 = <&pinctrl_uart6>;
	assigned-clocks = <&clks IMX7D_UART6_ROOT_SRC>;
 	assigned-clock-parents = <&clks IMX7D_PLL_SYS_MAIN_240M_CLK>;
 	/* fsl,uart-has-rtscts; */
	status = "okay";
};

&uart7 {
 	pinctrl-names = "default";
 	pinctrl-0 = <&pinctrl_uart7>;
	assigned-clocks = <&clks IMX7D_UART7_ROOT_SRC>;
 	assigned-clock-parents = <&clks IMX7D_PLL_SYS_MAIN_240M_CLK>;
 	/* fsl,uart-has-rtscts; */
	status = "okay";
};