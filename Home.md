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
			P = PTR;
			Q->info = info;
			Q->Rlink = PTR;
			if (PTR == nullptr){
				PTR = Q;
				PTR->Rlink = PTR;
				Q->Llink = PTR;
			}
			else{
				while (P->Rlink != PTR){
					P = P->Rlink;
				}
				P->Rlink = Q;
			}

		}
		void insertarLISTA2(String^ info){
			Nodo^ P = gcnew Nodo(), ^Q = gcnew Nodo();
			P = PTR;
			Q->info = info;
			Q->Rlink = PTR;
			if (PTR == nullptr){
				PTR = Q;
				PTR->Rlink = PTR;
				Q->Llink = PTR;
			}
			else{
				while (P->Rlink != PTR){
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
				P = antP->Llink;
				P->Rlink = antP;
				PTR = P;
		}
		void cambio(int jugardor){


		}
#pragma endregion
	private: System::Void button1_Click(System::Object^  sender, System::EventArgs^  e) {
				 for(int i = 1;i<=10;i++){
					insertar(i+"");
				 }
				 mostrar(listBox1,PTR);
				 textBox1->Text="";
			 }
	private: System::Void button2_Click(System::Object^  sender, System::EventArgs^  e) {
				int numero;
				 try{
					if(Regex::IsMatch(textBox1->Text, "\\d")){

						numero = 5;
						jose(numero);
						mostrar(listBox1,PTR);
						textBox1->Text="";

					}else{
						throw "excepcion del reglamento" ;
					}
				}catch(char* ex){
					String^ str = gcnew String(ex);
					MessageBox::Show("Se produjo el error \n"+str);
				}
			 }
};
}

