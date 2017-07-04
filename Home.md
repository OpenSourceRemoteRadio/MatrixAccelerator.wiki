# Welcome to the MatrixAccelerator wiki!
# Update in progress
# Overview

The most time-consuming procedure in DPD adaptation is matrix multiplication. The Generator matrix is to be multiplied with its transpose, as part of the DPD adaptation process. Matrix Accelerator was developed to reduce the computation time for this complex matrix multiplication and thereby improve the performance. The first row and one column are computed in FPGA accelerator. Remaining cells are derived from the computed elements. Following are the design details for matrix accelerator IP developed.
* Design Characteristics
– (7K x 13)’ * (7K x 13)
– Each Row is a shifted version of the previous row
– Each element is a complex number in Single Precision Floating Point
* Targeted latency
– In Arria 10 ~20µs @368.64MHz
* Targeted Resource Usage
– Floating Point DSP Blocks = 82

## Interface Specification

![Interface diagram](https://github.com/OpenSourceRemoteRadio/MatrixAccelerator/blob/master/doc/images/interface.png)

![Interface Specification](https://github.com/OpenSourceRemoteRadio/MatrixAccelerator/blob/master/doc/images/interface_des.png)

## Architecture

The accelerator, heart of this design is developed using DSP Builder and performs the task of vector multiplication. Each complex multiplication can be solved as 4 real multiplications/2 additions (1) or 3 multiplications/5 additions (2) Complex multiplication uses 4 multiplication and 2 additions as shown in the equation below.
(a+jb)×(c+jd)=a×c-b×d+j(a×d+b×c)
By reordering the operations, complex multiplication can be realized using 3 multiplication and 5 additions. Here, the term (a-b)×d appears in both real part and image part and needs to be calculated only once. This modification saves 25% multiplication and all the pre-adders can be absorbed into the DSP blocks.
(a+jb)×(c+jd)=(c-d)×a+(a-b)×d+j[(c+d)×b+(a-b)×d]
Above equation is implemented in DDSPBA as shown below.

![Architecture](https://github.com/OpenSourceRemoteRadio/MatrixAccelerator/blob/master/doc/images/dspba_arch.png)

## Matrix Accelerator Operation

The basic operation of matrix accelerator can be summarized in three steps.
* HPS prepares the matrix data in HPS DDR memory. The DMA descriptor setup is sending to the mSGDMA, which is capable of performing data movement operations between two memory spaces with preloaded instructions
* HPS triggers mSGDMA to move data from HPS DDR memory through F2SDRAM Bridge to FIFO in FPGA. After certain samples are moved, the FPGA accelerator starts to do calculation.
* HPS checks the calculation done signal from FPGA. Once it is high, the results will be read back from FPGA memory through H2F Bridge. Matrix accelerator IP is developed in DSPBA. One way to implement Matrix accelerator is to store all data in a memory and do vector based multiplication to output results in several clocks. But this method uses large number of DSP blocks for implementation. We opt the approach where the first row and first column elements alone is calculated. In this way, FPGA need not store all input elements and hence saves the DSP block usage. Streaming mode is used for data movement to reduce processing time to achieve a better system latency.

![System Architecture](https://github.com/OpenSourceRemoteRadio/MatrixAccelerator/blob/master/doc/images/system.png)

## Software flow sequence

Refer the below diagram for matrix accelerator Software flow sequence.

![Software Flow](https://github.com/OpenSourceRemoteRadio/MatrixAccelerator/blob/master/doc/images/software_flow.png)

HPS fills input matrix data in data in SDRAM. MSGDMA descriptor is sent from HPS to FPGA. Once HPS triggers MSGDMA the data starts to stream to FIFO in FPGA. After enough samples are stored, the matrix accelerator starts to consume the data and perform calculations. The first row and column elements of the matrix are calculated in FPGA. HPS will further use the first row and the first column results from FPGA to compute the remaining elements.

## Firmware description

The firmware source file for standalone matrix accelerator IP includes the following routines
1.	Calculation of first row elements and first column elements of the resultant matrix. Function written for this step is **Bt_x_A_single_row(B,A,Crow)** and **Bt_x_A_single_column(B,A,Ccol) **
2.	Calculation of the remaining elements of resultant matrix using the first row and column elements. Function written for this step is **remaining_element_comp(A, B, Crow, Ccol, C)** Please note that in the firmware file provided in with the package, both the steps are done in HPS. This is not the case when the IP is integrated with a system. In that case, the first step, calculation of first row and column of the resultant matrix is done in Matrix Accelerator IP(FPGA). The result is moved to HPS and remaining elements are calculated in HPS.
Please refer the following instructions during the system integration of Matrix Accelerator IP.
1.	Pass the input matrices A and B to FPGA (Matrix Accelerator IP) from HPS.
2.	Once Matrix Accelerator IP computes first row and column of the resultant matrix, move the results to HPS
3.	Pass the matrices A , B, First row elements and First column elements of the resultant matrix as input to function **remaining_element_comp(A, B, Crow, Ccol, C)**.
4.	The function computes complete resultant matrix as output.

## Tools and Tool versions used in developing this design

* Quartus, 15.1.1
* DSP Builder, 15.1.1

## Resource usage

The resource usage for the various DSPBA design blocks targeted to Arria 10, 10AS066N3F40E2SGE2 is

| Resource | Resource usage |
| --------------------- | --------------------- |
| DSP Blocks | 82 (Floating point DSP blocks) |
| Combinational ALUT logic | 1,974 |
| Dedicated Logic Registers | 2,651 |
| ALMs needed | 716 |



## FMAX

| Clock domains | Fmax(MHz) | Target frequency |
| ------------------ | ------------------ | ------------------ |
| DSP clock (Accelerator clock)| 405.02MHz | 368.64MHz |
| F2SDRAM bridge| 302.94MHz | 307.2MHz |
| H2F bridge | 279.96MHz | 245.76MHz |


![System Integration](https://github.com/OpenSourceRemoteRadio/MatrixAccelerator/blob/master/doc/images/system_integration.png)

The elements of matrices to be multiplied is stored in HPS DDR3. When MSGDMA is triggered by HPS, the input matrix elements which are used to calculate first row and first column of the resultant matrix is injected to the FIFO by MSGDMA. The matrix accelerator performs the complex multiplication and generates the results for a row and one column. The computed results are captured in the FPGA memory. The result stored in the FPGA memory is in turn transferred to HPS. The remaining elements of the resultant matrix is derived from the accelerator output elements. This process is carried out in HPS.








