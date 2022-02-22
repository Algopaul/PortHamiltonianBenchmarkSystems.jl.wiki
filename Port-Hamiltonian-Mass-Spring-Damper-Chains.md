This benchmark is the mass-spring-damper chain presented in Gug2012
[[Bibfile]](https://github.com/Amanibus/PortHamiltonianBenchmarkSystems/blob/7c7e588f9bd67ba4a5c67ac37768c9c43021e6e6/bibliography.tex#L9-L17) and illustrated in (link auf Figure).

The chain consists of 
<img src="https://render.githubusercontent.com/render/math?math=N = \frac{n}{2}"> masses <img src="https://render.githubusercontent.com/render/math?math=m_1,\,\ldots,\,m_{n/2}"> that are each connected with their neighboring masses by springs with spring constants <img src="https://render.githubusercontent.com/render/math?math=k_1,\,\ldots,\,k_{n/2}">. The last mass <img src="https://render.githubusercontent.com/render/math?math=m_{n/2}"> is connected to a wall via the spring <img src="https://render.githubusercontent.com/render/math?math=k_{n/2}"> while at the first mass <img src="https://render.githubusercontent.com/render/math?math=m_1"> an external force <img src="https://render.githubusercontent.com/render/math?math=u_1(\cdot)"> is applied. Moreover, each mass is connected with the ground by means of a damper with viscosities <img src="https://render.githubusercontent.com/render/math?math=d_1,\,\ldots,\,d_{n/2}">. This configuration leads to a second-order system of the form

<img src="https://render.githubusercontent.com/render/math?math=M\ddot{q}(t)+D\dot{q}(t)+Kq(t) = Bu(t)">,

where <img src="https://render.githubusercontent.com/render/math?math=q(t) = \begin{pmatrix} q_1(t),\,\ldots,\,q_{n/2}(t)\end{pmatrix}^T"> is the vector of displacements of each mass. Moreover, 

<img src="https://render.githubusercontent.com/render/math?math= M = \begin{bmatrix} m_1 & & & \\ & m_2 & & \\ & & \ddots & \\ & & & m_{n/2} \end{bmatrix}, \quad ">  

***
<table>
<tr>
<th> Description </th>
<th> Transfer Function </th>
</tr>
<tr>
<td>

MSD Chain used for PH-IRKA in Gug2012
[[Bibfile]](https://github.com/Amanibus/PortHamiltonianBenchmarkSystems/blob/7c7e588f9bd67ba4a5c67ac37768c9c43021e6e6/bibliography.tex#L9-L17) 


Transfer Function <br>
<img src="https://render.githubusercontent.com/render/math?math=H(s) = B^T Q (sI-(J-R)Q)^{-1} B">


**Downloads:**<br>
[![Gugercin MSD Build](https://github.com/Algopaul/PortHamiltonianBenchmarkSystems/actions/workflows/create_gugercin_msd_systems.yaml/badge.svg)](https://github.com/Algopaul/PortHamiltonianBenchmarkSystems/actions/workflows/create_gugercin_msd_systems.yaml)

<table>
<tr> <th> MAT </th> <th> HDF5 </th>
<tr> <td>

[MSD Chain N100](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/GugercinN100Mat.zip) <br>
[MSD Chain N1000](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/GugercinN1000Mat.zip) <br>
[MSD Chain N20000](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/GugercinN20000Mat.zip) <br>
[All MSD Chain Models](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/AllModelsMat.zip)

</td>
<td>

[MSD Chain N100](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/GugercinN100H5.zip) <br>
[MSD Chain N1000](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/GugercinN1000H5.zip) <br>
[MSD Chain N20000](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/GugercinN20000H5.zip) <br>
[All MSD Chain Models](https://nightly.link/Algopaul/PortHamiltonianBenchmarkSystems/workflows/create_gugercin_msd_systems.yaml/main/AllModelsH5.zip)

</td>

</table>
<td>


<img width="500" style="float: right;" src="https://github.com/Amanibus/PortHamiltonianBenchmarkSystems/blob/main/assets/gugercin.png">

</td>
</tr>
</table>