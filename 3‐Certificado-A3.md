Exemplo de configuração Simples, onde é existem apenas 1 A3 na maquina!

    import br.com.swconsultoria.certificado.Certificado;
    import br.com.swconsultoria.certificado.CertificadoService;
    import br.com.swconsultoria.certificado.TipoCertificadoA3;
    import br.com.swconsultoria.certificado.exception.CertificadoException;

    import java.io.File;
    import java.io.FileInputStream;
    import java.io.FileNotFoundException;

    /**
     * @author Samuel Oliveira - samuk.exe@hotmail.com
     */
    public class A3Dll {

        public static void main(String[] args) {
            try{
                Certificado certificado = certificadoA3Dll();
                System.out.println("Alias Certificado :" +certificado.getNome());
                System.out.println("Dias Restantes Certificado :" +certificado.getDiasRestantes());
                System.out.println("Validade Certificado :" +certificado.getVencimento());

                //PARA REGISTRAR O CERTIFICADO NA SESSAO, FAÇA SOMENTE EM PROJETOS EXTERNO
                //JAVA NFE, CTE E OUTRAS APIS MINHAS JA CONTEM ESTA INICIALIZAÇÃO
                CertificadoService.inicializaCertificado(certificado, new FileInputStream(new File("caminhoCacert")));

            }catch (CertificadoException | FileNotFoundException e){
                System.err.println(e.getMessage());
            }
        }

        private static Certificado certificadoA3Dll() throws CertificadoException {
            String marcaA3 = TipoCertificadoA3.TOKEN_ALADDIN.getMarca();
            String dllA3 = TipoCertificadoA3.TOKEN_ALADDIN.getDll();
            String senha = "123456";

            return CertificadoService.certificadoA3(marcaA3, dllA3, senha);
        }
    }