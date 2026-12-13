#include <Geode/Geode.hpp>
#include <Geode/modify/PauseLayer.hpp>
#include <geode.custom-keybinds/include/Keybinds.hpp>

using namespace geode::prelude;
using namespace keybinds;

// Whether the pause menu should be hidden whenever it is open.
static bool g_hidePauseMenu = false;

static PauseLayer* findPauseLayer() {
	auto scene = CCDirector::get()->getRunningScene();
	if (!scene) return nullptr;
	return scene->getChildByType<PauseLayer>(0);
}

// Keep newly opened pause menus hidden while the hide toggle is on.
class $modify(HidingPauseLayer, PauseLayer) {
	void customSetup() {
		PauseLayer::customSetup();
		if (g_hidePauseMenu) this->setVisible(false);
	}
};

// ---------- atomic actions ----------

static void toggleHideMenu() {
	g_hidePauseMenu = !g_hidePauseMenu;
	if (auto pause = findPauseLayer()) pause->setVisible(!g_hidePauseMenu);
}

static void toggleHitboxes() {
	auto pl = PlayLayer::get();
	if (!pl) return;
	pl->m_isDebugDrawEnabled = !pl->m_isDebugDrawEnabled;
	pl->updateDebugDraw();
}

static void togglePause() {
	auto pl = PlayLayer::get();
	if (!pl) return;
	if (auto pause = findPauseLayer()) {
		pause->onResume(nullptr);
	} else {
		pl->pauseGame(false);
	}
}

// ---------- combos ----------

static void runCombo(int n) {
	auto mod = Mod::get();
	auto key = [&](char const* what) {
		return fmt::format("combo{}-{}", n, what);
	};
	// Order matters: set the hide flag first so a menu opened by the pause
	// step in this same press is already hidden.
	if (mod->getSettingValue<bool>(key("hide-menu"))) toggleHideMenu();
	if (mod->getSettingValue<bool>(key("hitboxes"))) toggleHitboxes();
	if (mod->getSettingValue<bool>(key("pause"))) togglePause();
}

// ---------- keybind registration ----------

static void registerAction(
	std::string id, std::string name, std::string desc,
	enumKeyCodes defaultKey, std::function<void()> fn
) {
	auto fullId = fmt::format("{}/{}", Mod::get()->getID(), id);
	BindManager::get()->registerBindable({
		fullId, name, desc,
		{ Keybind::create(defaultKey, Modifier::None) },
		"Action Combos"
	});
	new EventListener([fn](InvokeBindEvent* event) {
		if (event->isDown()) fn();
		return ListenerResult::Propagate;
	}, InvokeBindFilter(nullptr, fullId));
}

$execute {
	registerAction("toggle-pause", "Toggle Pause", "Pause or resume the level",
		KEY_F6, [] { togglePause(); });
	registerAction("toggle-hitboxes", "Toggle Hitboxes", "Show or hide hitboxes",
		KEY_F7, [] { toggleHitboxes(); });
	registerAction("toggle-hide-menu", "Toggle Hide Pause Menu", "Hide or show the pause menu",
		KEY_F8, [] { toggleHideMenu(); });

	registerAction("combo-1", "Combo 1", "Runs the actions enabled for Combo 1 in the mod settings",
		KEY_F9, [] { runCombo(1); });
	registerAction("combo-2", "Combo 2", "Runs the actions enabled for Combo 2 in the mod settings",
		KEY_F10, [] { runCombo(2); });
	registerAction("combo-3", "Combo 3", "Runs the actions enabled for Combo 3 in the mod settings",
		KEY_F11, [] { runCombo(3); });
}
