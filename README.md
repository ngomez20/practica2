/*/switch (opc) {
    {
    case 1:
        cout <<"lunes";
        break;
    case 2:
        cout <<"martes";
        break; /*/
#include <iostream>
using namespace std;
int opc=0;

int main() {
    cout <<"ingrese un numero entre 1 y 7: ";
    cin >>opc;
    switch (opc) {
    case 1:
        cout <<"lunes";
        break;
    case 2:
        cout <<"martes";
        break;
    case 3: 
        cout <<"miercoles";
        break;
    case 4: 
        cout <<"jueves";
        break;
    case 5: 
        cout <<"viernes";
        break;
    case 6: 
        cout <<"sabado";
        break;
    case 7: 
        cout <<"domingo";
        break;   
    default: 
    cout <<"el valor ingresado es invalido";
        break;

        return 0;
    }
}