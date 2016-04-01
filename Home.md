ref struct Nodo
    {
        String^ info;
        Nodo^ Llink;
        Nodo^ Rlink;
    };
    static Nodo^ PTR = nullptr;

    void mostrar(ListBox^ l, Nodo^ ptr){
        l->Items->Clear();
        Nodo^ P = gcnew Nodo;
        P = ptr;
        if(ptr == nullptr){
            return;
        }
        do{
            l->Items->Add(P->info);
            P = P->Rlink;
        }while(P != ptr);
    }
    void mostrarLISTA1(ListBox^ l, Nodo^ ptr1){
        l->Items->Clear();
        Nodo^ P = gcnew Nodo;
        P = ptr1;
        if(ptr1 == nullptr){
            return;
        }
        do{
            l->Items->Add(P->info);
            P = P->Rlink;
        }while(P != ptr1);
    }
    void mostrarLISTA2(ListBox^ l, Nodo^ ptr2){
        l->Items->Clear();
        Nodo^ P = gcnew Nodo;
        P = ptr2;
        if(ptr2 == nullptr){
            return;
        }
        do{
            l->Items->Add(P->info);
            P = P->Rlink;
        }while(P != ptr2);
    }

    void insertar(String^ info){
        Nodo^ P = gcnew Nodo(), ^Q = gcnew Nodo();
        P =PTR;
        Q->info = info;
        Q->Rlink = PTR;
        if(PTR == nullptr){
            PTR = Q;
            PTR->Rlink = PTR;
            Q->Llink = PTR;
        }else{
            while(P->Rlink != PTR){
                P = P->Rlink;
            }
            P->Rlink = Q;
            PTR->Llink = Q;
            Q->Llink = P;
        }

    }
    void insertarLISTA1(String^ info){
        Nodo^ P = gcnew Nodo(), ^Q = gcnew Nodo();
        P = PTR1;
        Q->info = info;
        Q->Rlink = PTR1;
        if (PTR1 == nullptr){
            PTR1 = Q;
            PTR1->Rlink = PTR1;
            Q->Llink = PTR1;
        }
        else{
            while (P->Rlink != PTR1){
                P = P->Rlink;
            }
            P->Rlink = Q;
        }

    }
    void insertarLISTA2(String^ info){
        Nodo^ P = gcnew Nodo(), ^Q = gcnew Nodo();
        P = PTR2;
        Q->info = info;
        Q->Rlink = PTR2;
        if (PTR2 == nullptr){
            PTR2 = Q;
            PTR2->Rlink = PTR2;
            Q->Llink = PTR2;
        }
        else{
            while (P->Rlink != PTR2){
                P = P->Rlink;
            }
            P->Rlink = Q;
        }

    }

    void jose(int num){
        int cop;
        Nodo^ P = gcnew Nodo(), ^antP = gcnew Nodo(); 
        P = PTR;
            cop = num  ;
            while(cop  >= 1){
                antP = P;
                P = P->Rlink;
                cop--;

            }

            antP->Rlink = P->Rlink;
	    insertarLISTA1(P->info)
            P = antP->Rlink;
            PTR = P;
            P->Llink = antP;

    }
    void joseINVER(int num){
        int cop;
        Nodo^ P = gcnew Nodo(), ^antP = gcnew Nodo();
        P = PTR;
            cop = num;
            while (cop >= 1){
                antP = P;
                P = P->Llink;   
                cop--;
            }

            antP->Llink = P->Llink;
	    insertarLISTA2(P->info)
            P = antP->Llink;
            P->Rlink = antP;
            PTR = P;
    }
    void cambio(int jugardor){


    }
pragma endregion
private: System::Void button1_Click(System::Object^  sender, System::EventArgs^  e) {
             for(int i = 1;i<=10;i++){
                insertar(i+"");
             }
             mostrar(listBox1,PTR);
             textBox1->Text="";
         }
private: System::Void button2_Click(System::Object^  sender, System::EventArgs^  e) {
            int numero;
	    int x=0;
             try{
                if(Regex::IsMatch(textBox1->Text, "\\d")){	
		    srand(time(NULL)); 
                    numero =1+(rand()%7); ;
		    if(x==0){
		    	x=1;
		   	 jose(numero);
                  	  mostrar(listBox1,PTR);
                    	textBox1->Text="";
		    }else{
                    	joseINVER(numero);
                   	 mostrar(listBox1,PTR);
                   	 textBox1->Text="";
		    
		    x=0;
		    }

                }else{
                    throw "excepcion del reglamento" ;
                }
            }catch(char* ex){
                String^ str = gcnew String(ex);
                MessageBox::Show("Se produjo el error \n"+str);
            }
         }
}; }