// Importando os pacotes necessários do Flutter
import 'package:flutter/material.dart';
import 'package:provaflutter_targetsistemas/features/capture_infos/view/capture_infos_page.dart';
import 'package:provaflutter_targetsistemas/features/login/view/login_page.dart';

// ## Classe `AppRoutes`
// A classe `AppRoutes` é responsável por definir as rotas do aplicativo.

class AppRoutes {
  // Mapa que associa o nome da rota a uma função que constrói o widget correspondente
  Map<String, Widget Function(BuildContext)> routesMap = {
    // - Rota de login
    '/login': (context) => const LoginPage(),

    // - Rota para captura de informações
    '/capture_infos': (context) => const CaptureInfosPage(),
  };
}